# Go client guide

Go clients can use the generated code that ships in the PimoDash module, so no code generation is needed. The example below was built with grpc-go 1.85 and run against `pimodashd`.

## Option A: import the generated package (recommended)

```bash
go get github.com/mario713/pimodash@latest
```

```go
import pimodashv1 "github.com/mario713/pimodash/gen/go/pimodash/v1"
```

The package contains the message types and the `*ServiceClient` stubs for all four services. It pulls in `google.golang.org/grpc`, `google.golang.org/protobuf` and the protovalidate Go types.

## Option B: generate your own stubs

To vendor the API into another module, export the protos with their dependency and generate with buf:

```bash
buf export https://github.com/mario713/PimoDash.git --output proto
```

`buf.gen.yaml`:

```yaml
version: v2
managed:
  enabled: true
  override:
    - file_option: go_package_prefix
      value: example.com/yourapp/gen
  disable:
    - file_option: go_package
      module: buf.build/bufbuild/protovalidate
plugins:
  - remote: buf.build/protocolbuffers/go
    out: gen
    opt: paths=source_relative
  - remote: buf.build/grpc/go
    out: gen
    opt: paths=source_relative
inputs:
  - directory: proto
```

```bash
buf generate
go get buf.build/gen/go/bufbuild/protovalidate/protocolbuffers/go
```

The rest of this page uses option A.

## Authentication

Attach the bearer token with `grpc.WithPerRPCCredentials`. `RequireTransportSecurity` returns `false` so the token can be sent over a plaintext connection; return `true` once the server has TLS.

```go
type bearer string

func (t bearer) GetRequestMetadata(context.Context, ...string) (map[string]string, error) {
	return map[string]string{"authorization": "Bearer " + string(t)}, nil
}

func (bearer) RequireTransportSecurity() bool { return false }
```

## Example

Prints the attached display, draws text, refreshes and waits for the panel, then uploads the file named by `ASSET` as the asset `logo.png`.

```go
package main

import (
	"context"
	"fmt"
	"io"
	"log"
	"os"
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"

	pimodashv1 "github.com/mario713/pimodash/gen/go/pimodash/v1"
)

type bearer string

func (t bearer) GetRequestMetadata(context.Context, ...string) (map[string]string, error) {
	return map[string]string{"authorization": "Bearer " + string(t)}, nil
}

func (bearer) RequireTransportSecurity() bool { return false }

func main() {
	conn, err := grpc.NewClient(os.Getenv("PIMODASH_ADDR"),
		grpc.WithTransportCredentials(insecure.NewCredentials()),
		grpc.WithPerRPCCredentials(bearer(os.Getenv("PIMODASH_TOKEN"))),
	)
	if err != nil {
		log.Fatal(err)
	}
	defer conn.Close()

	ctx := context.Background()
	device := pimodashv1.NewDeviceServiceClient(conn)
	display := pimodashv1.NewDisplayServiceClient(conn)
	assets := pimodashv1.NewAssetServiceClient(conn)

	info, err := device.GetDeviceInfo(ctx, &pimodashv1.GetDeviceInfoRequest{})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%s (%dx%d)\n", info.GetDisplay().GetName(), info.GetDisplay().GetWidth(), info.GetDisplay().GetHeight())

	_, err = display.Draw(ctx, &pimodashv1.DrawRequest{Ops: []*pimodashv1.DrawOp{{
		Op: &pimodashv1.DrawOp_Text{Text: &pimodashv1.DrawText{
			Text:     "Hello from Go",
			Position: &pimodashv1.Point{X: 40, Y: 40},
			Font:     &pimodashv1.Font{Source: &pimodashv1.Font_Builtin{Builtin: pimodashv1.BuiltinFont_BUILTIN_FONT_BOLD}},
			Size:     64,
			Paint:    &pimodashv1.Paint{Kind: &pimodashv1.Paint_Ink{Ink: pimodashv1.Ink_INK_RED}},
		}},
	}}})
	if err != nil {
		log.Fatal(err)
	}

	refreshCtx, cancel := context.WithTimeout(ctx, 90*time.Second)
	defer cancel()
	res, err := display.Refresh(refreshCtx, &pimodashv1.RefreshRequest{Wait: true})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println("refresh", res.GetRefreshId(), res.GetState())

	if path := os.Getenv("ASSET"); path != "" {
		data, err := os.ReadFile(path)
		if err != nil {
			log.Fatal(err)
		}
		stream, err := assets.UploadAsset(ctx)
		if err != nil {
			log.Fatal(err)
		}
		err = stream.Send(&pimodashv1.UploadAssetRequest{Part: &pimodashv1.UploadAssetRequest_Header{
			Header: &pimodashv1.UploadAssetHeader{Id: "logo.png"},
		}})
		for off := 0; err == nil && off < len(data); off += 64 << 10 {
			chunk := data[off:min(off+64<<10, len(data))]
			err = stream.Send(&pimodashv1.UploadAssetRequest{Part: &pimodashv1.UploadAssetRequest_Chunk{Chunk: chunk}})
		}
		if err != nil && err != io.EOF {
			log.Fatal(err)
		}
		stored, err := stream.CloseAndRecv()
		if err != nil {
			log.Fatal(err)
		}
		fmt.Println("stored", stored.GetAsset().GetId(), stored.GetAsset().GetSizeBytes())
	}
}
```

Run it:

```bash
export PIMODASH_TOKEN=$(ssh <user>@<pi> sudo cat /etc/pimodash/token)
PIMODASH_ADDR=<pi>:50051 ASSET=logo.png go run .
```

## Notes

| Topic | Detail |
| --- | --- |
| `oneof` fields | Wrapper types named `<Message>_<Field>`, e.g. `&pimodashv1.DrawOp_Text{Text: ...}`, `&pimodashv1.Paint_Ink{Ink: ...}` |
| Enums | `pimodashv1.Ink_INK_RED`, `pimodashv1.Speed_SPEED_FAST` |
| Deadlines | Use a context timeout of at least 90 s for `Refresh` and `ShowImage` with `Wait: true` |
| Streams | `WatchDisplay` and `WatchButtons` return a stream; call `Recv()` until it returns an error |
| Errors | `status.Code(err)` gives the gRPC code; see [gRPC API reference](gRPC-API-Reference#error-codes) |
| TLS | Replace `insecure.NewCredentials()` with `credentials.NewTLS(&tls.Config{...})`; add a client certificate for mutual TLS |
