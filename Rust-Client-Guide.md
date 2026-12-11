# Rust client guide

This guide builds a Rust client for PimoDash with [tonic](https://github.com/hyperium/tonic) and [prost](https://github.com/tokio-rs/prost). The example below was compiled with tonic 0.14 and run against `pimodashd`.

## Prerequisites

- Rust (edition 2024)
- `protoc` on `PATH` (`brew install protobuf` or `apt install protobuf-compiler`)
- [buf](https://buf.build/docs/cli/installation/) to export the proto files

## 1. Export the proto files

The API imports `buf/validate/validate.proto` from protovalidate. `buf export` writes the PimoDash protos together with that dependency. From a checkout of the PimoDash repository:

```bash
buf export . --output ../pimodash-client/proto
```

Resulting tree:

```
proto/
├── buf/validate/validate.proto
└── pimodash/v1/{asset,device,display,peripheral,types}.proto
```

The `google/protobuf` well-known types are provided by `prost-types`.

## 2. Cargo.toml

```toml
[package]
name = "pimodash-client"
version = "0.1.0"
edition = "2024"

[dependencies]
prost = "0.14"
prost-types = "0.14"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
tonic = "0.14"
tonic-prost = "0.14"

[build-dependencies]
tonic-prost-build = "0.14"
```

## 3. build.rs

Generate client stubs only:

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    tonic_prost_build::configure()
        .build_server(false)
        .compile_protos(
            &[
                "proto/pimodash/v1/asset.proto",
                "proto/pimodash/v1/device.proto",
                "proto/pimodash/v1/display.proto",
                "proto/pimodash/v1/peripheral.proto",
            ],
            &["proto"],
        )?;
    Ok(())
}
```

## 4. Client

Every call except the health service needs `authorization: Bearer <token>` metadata. An interceptor adds it to each request; the closure is `Clone`, so one instance serves all service clients on a shared `Channel`.

The example reads `PIMODASH_ADDR` and `PIMODASH_TOKEN`, prints the attached display, draws a line of text, refreshes and waits for the glass to update. With `PIMODASH_WATCH` set it then streams button events.

```rust
use std::time::Duration;

use tonic::metadata::MetadataValue;
use tonic::transport::Channel;
use tonic::{Request, Status};

pub mod pb {
    tonic::include_proto!("pimodash.v1");
}

use pb::device_service_client::DeviceServiceClient;
use pb::display_service_client::DisplayServiceClient;
use pb::peripheral_service_client::PeripheralServiceClient;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let addr = std::env::var("PIMODASH_ADDR").unwrap_or_else(|_| "http://raspberrypi.local:50051".into());
    let token = std::env::var("PIMODASH_TOKEN")?;
    let bearer: MetadataValue<_> = format!("Bearer {token}").parse()?;

    let auth = move |mut req: Request<()>| -> Result<Request<()>, Status> {
        req.metadata_mut().insert("authorization", bearer.clone());
        Ok(req)
    };

    let channel = Channel::from_shared(addr)?.connect().await?;
    let mut device = DeviceServiceClient::with_interceptor(channel.clone(), auth.clone());
    let mut display = DisplayServiceClient::with_interceptor(channel.clone(), auth.clone());
    let mut peripherals = PeripheralServiceClient::with_interceptor(channel, auth);

    let info = device.get_device_info(pb::GetDeviceInfoRequest {}).await?.into_inner();
    if let Some(d) = &info.display {
        println!("{} ({}x{})", d.name, d.width, d.height);
    }

    let headline = pb::DrawOp {
        op: Some(pb::draw_op::Op::Text(pb::DrawText {
            text: "Hello from Rust".into(),
            position: Some(pb::Point { x: 40, y: 40 }),
            font: Some(pb::Font {
                source: Some(pb::font::Source::Builtin(pb::BuiltinFont::Bold as i32)),
            }),
            size: 64.0,
            paint: Some(pb::Paint {
                kind: Some(pb::paint::Kind::Ink(pb::Ink::Red as i32)),
            }),
            ..Default::default()
        })),
    };
    display
        .draw(pb::DrawRequest { ops: vec![headline], antialias: false })
        .await?;

    let mut refresh = Request::new(pb::RefreshRequest { wait: true, ..Default::default() });
    refresh.set_timeout(Duration::from_secs(90));
    let done = display.refresh(refresh).await?.into_inner();
    println!("refresh {} {:?}", done.refresh_id, done.state());

    if std::env::var("PIMODASH_WATCH").is_ok() {
        let mut events = peripherals
            .watch_buttons(pb::WatchButtonsRequest {})
            .await?
            .into_inner();
        while let Some(msg) = events.message().await? {
            if let Some(ev) = msg.event {
                println!("{:?} {:?}", ev.button(), ev.action());
            }
        }
    }
    Ok(())
}
```

Run it:

```bash
export PIMODASH_TOKEN=$(ssh <user>@<pi> sudo cat /etc/pimodash/token)
PIMODASH_ADDR=http://<pi>:50051 cargo run
```

## Notes on the generated code

| Proto | Rust |
| --- | --- |
| `package pimodash.v1` | `tonic::include_proto!("pimodash.v1")` |
| `service DisplayService` | `pb::display_service_client::DisplayServiceClient` |
| `oneof op` in `DrawOp` | `pb::draw_op::Op` enum, field `op: Option<Op>` |
| Message fields | `Option<T>`; use `..Default::default()` for the rest |
| Enum fields | stored as `i32`: `pb::Ink::Red as i32`; read with the generated getter, e.g. `ev.button()` |
| `bytes` | `Vec<u8>`, e.g. `pb::show_image_request::Source::Data(std::fs::read("photo.jpg")?)` |
| `google.protobuf.Timestamp` / `Duration` | `prost_types::Timestamp` / `prost_types::Duration` |

## Deadlines

Set a deadline on refresh calls with `wait: true`. A full refresh takes tens of seconds and up to about a minute on the 13.3" panel:

```rust
let mut req = Request::new(pb::RefreshRequest { wait: true, ..Default::default() });
req.set_timeout(Duration::from_secs(90));
```

Cancelling a call does not cancel a refresh that has already been queued.

## Uploading assets

`UploadAsset` is a client stream: a header with the asset id, then chunks.

```rust
use pb::asset_service_client::AssetServiceClient;
use pb::upload_asset_request::Part;

let bytes = std::fs::read("logo.png")?;
let mut parts = vec![pb::UploadAssetRequest {
    part: Some(Part::Header(pb::UploadAssetHeader { id: "logo.png".into() })),
}];
parts.extend(bytes.chunks(64 * 1024).map(|c| pb::UploadAssetRequest {
    part: Some(Part::Chunk(c.to_vec())),
}));

let mut assets = AssetServiceClient::with_interceptor(channel.clone(), auth.clone());
let stored = assets.upload_asset(tokio_stream::iter(parts)).await?.into_inner();
```

This needs `tokio-stream = "0.1"` in `[dependencies]`.

## TLS

When the server has `server.tls.cert_file` set, enable tonic's TLS feature (`tonic = { version = "0.14", features = ["tls-ring", "tls-native-roots"] }`) and configure the channel with `ClientTlsConfig`. For a self-signed server certificate pass its CA with `ClientTlsConfig::new().ca_certificate(...)`; for mutual TLS add `.identity(...)`. See the [tonic TLS documentation](https://docs.rs/tonic/latest/tonic/transport/struct.ClientTlsConfig.html).
