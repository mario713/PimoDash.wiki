# Java client guide

This guide builds a Java client with [grpc-java](https://github.com/grpc/grpc-java) and the [protobuf Gradle plugin](https://github.com/google/protobuf-gradle-plugin), which downloads `protoc` and the gRPC code generator itself. The example below was built with Gradle 9, grpc-java 1.82 and protobuf 4.31, and run on Java 22 against `pimodashd`.

## Prerequisites

- Java 11 or newer
- Gradle 8 or newer
- [buf](https://buf.build/docs/cli/installation/) to export the proto files

## 1. Export the proto files

From a checkout of the PimoDash repository, export the API together with its protovalidate dependency into the Gradle source set:

```bash
buf export . --output ../pimodash-client/src/main/proto
```

## 2. Build configuration

`settings.gradle`:

```groovy
rootProject.name = 'pimodash-client'
```

`build.gradle`:

```groovy
plugins {
    id 'application'
    id 'com.google.protobuf' version '0.9.6'
}

def grpcVersion = '1.82.0'
def protobufVersion = '4.31.1'

repositories {
    mavenCentral()
}

dependencies {
    implementation "io.grpc:grpc-netty-shaded:${grpcVersion}"
    implementation "io.grpc:grpc-protobuf:${grpcVersion}"
    implementation "io.grpc:grpc-stub:${grpcVersion}"
    implementation "com.google.protobuf:protobuf-java:${protobufVersion}"
    compileOnly 'org.apache.tomcat:annotations-api:6.0.53'
}

protobuf {
    protoc { artifact = "com.google.protobuf:protoc:${protobufVersion}" }
    plugins {
        grpc { artifact = "io.grpc:protoc-gen-grpc-java:${grpcVersion}" }
    }
    generateProtoTasks {
        all()*.plugins { grpc {} }
    }
}

application {
    mainClass = 'example.Main'
}
```

`gradle build` generates the sources under `build/generated/sources/proto/main`. `annotations-api` provides the `@javax.annotation.Generated` annotation used by the gRPC stubs.

## 3. Generated classes

The proto files set no Java options, so each file becomes one outer class in the package `pimodash.v1` and the messages are nested in it:

| Proto file | Outer class | Example |
| --- | --- | --- |
| `asset.proto` | `AssetOuterClass` | `AssetOuterClass.UploadAssetRequest` |
| `device.proto` | `Device` | `Device.GetDeviceInfoRequest` |
| `display.proto` | `Display` | `Display.DrawRequest` |
| `peripheral.proto` | `Peripheral` | `Peripheral.WatchButtonsResponse` |
| `types.proto` | `Types` | `Types.Paint`, `Types.Ink` |

The service stubs are top-level classes: `DeviceServiceGrpc`, `DisplayServiceGrpc`, `AssetServiceGrpc`, `PeripheralServiceGrpc`.

## 4. Client

A header interceptor attaches the bearer token to every call on the channel. The example prints the attached display, draws text, refreshes and waits for the panel, then uploads the file named by `ASSET` with the asynchronous stub, because `UploadAsset` is a client stream.

`src/main/java/example/Main.java`:

```java
package example;

import com.google.protobuf.ByteString;
import io.grpc.Grpc;
import io.grpc.InsecureChannelCredentials;
import io.grpc.ManagedChannel;
import io.grpc.Metadata;
import io.grpc.stub.MetadataUtils;
import io.grpc.stub.StreamObserver;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.TimeUnit;
import pimodash.v1.AssetOuterClass.UploadAssetHeader;
import pimodash.v1.AssetOuterClass.UploadAssetRequest;
import pimodash.v1.AssetOuterClass.UploadAssetResponse;
import pimodash.v1.AssetServiceGrpc;
import pimodash.v1.Device.GetDeviceInfoRequest;
import pimodash.v1.Device.GetDeviceInfoResponse;
import pimodash.v1.DeviceServiceGrpc;
import pimodash.v1.Display.BuiltinFont;
import pimodash.v1.Display.DrawOp;
import pimodash.v1.Display.DrawRequest;
import pimodash.v1.Display.DrawText;
import pimodash.v1.Display.Font;
import pimodash.v1.Display.RefreshRequest;
import pimodash.v1.Display.RefreshResponse;
import pimodash.v1.DisplayServiceGrpc;
import pimodash.v1.Types.Ink;
import pimodash.v1.Types.Paint;
import pimodash.v1.Types.Point;

public final class Main {
    public static void main(String[] args) throws Exception {
        String target = System.getenv().getOrDefault("PIMODASH_ADDR", "raspberrypi.local:50051");

        Metadata headers = new Metadata();
        headers.put(Metadata.Key.of("authorization", Metadata.ASCII_STRING_MARSHALLER),
                "Bearer " + System.getenv("PIMODASH_TOKEN"));

        ManagedChannel channel = Grpc.newChannelBuilder(target, InsecureChannelCredentials.create())
                .intercept(MetadataUtils.newAttachHeadersInterceptor(headers))
                .build();
        try {
            var device = DeviceServiceGrpc.newBlockingStub(channel);
            var display = DisplayServiceGrpc.newBlockingStub(channel);

            GetDeviceInfoResponse info = device.getDeviceInfo(GetDeviceInfoRequest.getDefaultInstance());
            System.out.printf("%s (%dx%d)%n", info.getDisplay().getName(),
                    info.getDisplay().getWidth(), info.getDisplay().getHeight());

            DrawText text = DrawText.newBuilder()
                    .setText("Hello from Java")
                    .setPosition(Point.newBuilder().setX(40).setY(40))
                    .setFont(Font.newBuilder().setBuiltin(BuiltinFont.BUILTIN_FONT_BOLD))
                    .setSize(64)
                    .setPaint(Paint.newBuilder().setInk(Ink.INK_RED))
                    .build();
            display.draw(DrawRequest.newBuilder().addOps(DrawOp.newBuilder().setText(text)).build());

            RefreshResponse done = display.withDeadlineAfter(90, TimeUnit.SECONDS)
                    .refresh(RefreshRequest.newBuilder().setWait(true).build());
            System.out.println("refresh " + done.getRefreshId() + " " + done.getState());

            String asset = System.getenv("ASSET");
            if (asset != null) {
                UploadAssetResponse stored = upload(channel, "logo.png", Files.readAllBytes(Path.of(asset)));
                System.out.println("stored " + stored.getAsset().getId() + " " + stored.getAsset().getSizeBytes());
            }
        } finally {
            channel.shutdownNow().awaitTermination(5, TimeUnit.SECONDS);
        }
    }

    static UploadAssetResponse upload(ManagedChannel channel, String id, byte[] data) throws Exception {
        CompletableFuture<UploadAssetResponse> result = new CompletableFuture<>();
        StreamObserver<UploadAssetRequest> requests = AssetServiceGrpc.newStub(channel)
                .uploadAsset(new StreamObserver<>() {
                    public void onNext(UploadAssetResponse value) { result.complete(value); }
                    public void onError(Throwable t) { result.completeExceptionally(t); }
                    public void onCompleted() {}
                });
        requests.onNext(UploadAssetRequest.newBuilder()
                .setHeader(UploadAssetHeader.newBuilder().setId(id)).build());
        for (int off = 0; off < data.length; off += 64 * 1024) {
            int len = Math.min(64 * 1024, data.length - off);
            requests.onNext(UploadAssetRequest.newBuilder()
                    .setChunk(ByteString.copyFrom(data, off, len)).build());
        }
        requests.onCompleted();
        return result.get();
    }
}
```

Run it:

```bash
export PIMODASH_TOKEN=$(ssh <user>@<pi> sudo cat /etc/pimodash/token)
PIMODASH_ADDR=<pi>:50051 ASSET=logo.png gradle run
```

## Notes

| Topic | Detail |
| --- | --- |
| `oneof` fields | One setter per case: `DrawOp.newBuilder().setText(...)`, `Paint.newBuilder().setInk(...)`; read with `getOpCase()` |
| Enums | `Types.Ink.INK_RED`, `Types.Speed.SPEED_FAST` |
| Deadlines | `stub.withDeadlineAfter(90, TimeUnit.SECONDS)` for `refresh` and `showImage` with `wait` set |
| Server streams | The blocking stub returns an `Iterator<WatchDisplayResponse>`; loop with `hasNext()`/`next()`, or use the async stub with a `StreamObserver` |
| Errors | Calls throw `StatusRuntimeException`; `e.getStatus().getCode()` gives the gRPC code |
| TLS | Replace `InsecureChannelCredentials.create()` with `TlsChannelCredentials.newBuilder().trustManager(caFile).build()`; add `.keyManager(cert, key)` for mutual TLS |
| Nicer class names | Generate with buf managed mode and `java_multiple_files: true` to get top-level message classes |
