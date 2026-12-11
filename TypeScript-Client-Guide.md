# TypeScript client guide

This guide builds a Node.js client with [Connect-ES](https://connectrpc.com/docs/node/getting-started) v2 and its gRPC transport. Code is generated with `protoc-gen-es` through buf. The example below was run on Node 24 against `pimodashd`.

Browsers cannot speak native gRPC; this guide targets Node.js. A browser client needs a gRPC-Web proxy in front of `pimodashd`.

## Prerequisites

- Node.js 20 or newer
- [buf](https://buf.build/docs/cli/installation/)

## 1. Project setup

```bash
mkdir pimodash-client && cd pimodash-client
npm init -y && npm pkg set type=module
npm install @connectrpc/connect @connectrpc/connect-node @bufbuild/protobuf
npm install -D @bufbuild/protoc-gen-es typescript tsx @types/node
```

## 2. Export the proto files

From a checkout of the PimoDash repository, export the API together with its protovalidate dependency:

```bash
buf export . --output ../pimodash-client/proto
```

## 3. Generate code

`buf.gen.yaml`:

```yaml
version: v2
inputs:
  - directory: proto
plugins:
  - local: protoc-gen-es
    out: src/gen
    opt:
      - target=ts
      - import_extension=js
```

```bash
PATH=$PWD/node_modules/.bin:$PATH buf generate
```

This writes `src/gen/pimodash/v1/*_pb.ts` with the message schemas and service descriptors (`DeviceService`, `DisplayService`, `AssetService`, `PeripheralService`). `import_extension=js` keeps the imports valid under `NodeNext` module resolution.

`tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "include": ["src"]
}
```

## 4. Client

An interceptor adds the bearer token to every request. The example prints the attached display, draws text, refreshes and waits for the panel, then uploads the file named by `ASSET`.

```typescript
import { readFile } from "node:fs/promises";
import { createClient, type Interceptor } from "@connectrpc/connect";
import { createGrpcTransport } from "@connectrpc/connect-node";
import { create } from "@bufbuild/protobuf";

import { DeviceService } from "./gen/pimodash/v1/device_pb.js";
import { BuiltinFont, DisplayService, RefreshState } from "./gen/pimodash/v1/display_pb.js";
import { AssetService, UploadAssetRequestSchema } from "./gen/pimodash/v1/asset_pb.js";
import { Ink } from "./gen/pimodash/v1/types_pb.js";

const token = process.env.PIMODASH_TOKEN!;

const auth: Interceptor = (next) => (req) => {
  req.header.set("authorization", `Bearer ${token}`);
  return next(req);
};

const transport = createGrpcTransport({
  baseUrl: process.env.PIMODASH_ADDR ?? "http://raspberrypi.local:50051",
  interceptors: [auth],
});

const device = createClient(DeviceService, transport);
const display = createClient(DisplayService, transport);
const assets = createClient(AssetService, transport);

const info = await device.getDeviceInfo({});
console.log(`${info.display?.name} (${info.display?.width}x${info.display?.height})`);

await display.draw({
  ops: [
    {
      op: {
        case: "text",
        value: {
          text: "Hello from TypeScript",
          position: { x: 40, y: 40 },
          font: { source: { case: "builtin", value: BuiltinFont.BOLD } },
          size: 64,
          paint: { kind: { case: "ink", value: Ink.RED } },
        },
      },
    },
  ],
});

const done = await display.refresh({ wait: true }, { timeoutMs: 90_000 });
console.log("refresh", done.refreshId.toString(), RefreshState[done.state]);

if (process.env.ASSET) {
  const data = await readFile(process.env.ASSET);
  async function* parts() {
    yield create(UploadAssetRequestSchema, { part: { case: "header", value: { id: "logo.png" } } });
    for (let off = 0; off < data.length; off += 64 * 1024) {
      yield create(UploadAssetRequestSchema, {
        part: { case: "chunk", value: data.subarray(off, off + 64 * 1024) },
      });
    }
  }
  const stored = await assets.uploadAsset(parts());
  console.log("stored", stored.asset?.id, stored.asset?.sizeBytes.toString());
}
```

Run it:

```bash
export PIMODASH_TOKEN=$(ssh <user>@<pi> sudo cat /etc/pimodash/token)
PIMODASH_ADDR=http://<pi>:50051 ASSET=logo.png npx tsx src/main.ts
```

## Notes

| Topic | Detail |
| --- | --- |
| `oneof` fields | `{ case: "text", value: {...} }` objects; `case` is the field name in camelCase |
| Enums | TypeScript enums without the prefix: `Ink.RED`, `Speed.FAST`; `RefreshState[n]` gives the name |
| 64-bit integers | `uint64` fields such as `refreshId` and `sizeBytes` are `bigint` |
| Plain objects | Request arguments accept plain object literals; use `create(Schema, ...)` where a message instance is required, as in the upload stream |
| Deadlines | Pass `{ timeoutMs: 90_000 }` on `refresh` and `showImage` with `wait: true` |
| Server streams | `for await (const ev of display.watchDisplay({})) { ... }` |
| Errors | Calls reject with `ConnectError`; `err.code` is a `Code` value, e.g. `Code.Unauthenticated` |
| TLS | Use an `https://` base URL; pass `nodeOptions` with `ca`, `cert` and `key` to `createGrpcTransport` for a private CA or mutual TLS |
