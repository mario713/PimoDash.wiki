# UploadAsset

| Service | Kind | Full name |
| --- | --- | --- |
| [AssetService](gRPC-API-Reference#assetservice) | client stream | `pimodash.v1.AssetService/UploadAsset` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc UploadAsset(stream UploadAssetRequest) returns (UploadAssetResponse);
```

Stores an image or a font on the Pi under an id. The file is sent as a client
stream of chunks. The daemon recognises images and fonts by their content,
checks that the file can be decoded, and stores it. Uploading to an existing id
replaces that asset.

## Request

A stream of messages; each message sets exactly one of:

| Field | Type | Description |
| --- | --- | --- |
| `header` | `UploadAssetHeader` | First message only: `{ id }`. |
| `chunk` | `bytes` | Every following message: the next part of the file. |

## Response

| Field | Type | Description |
| --- | --- | --- |
| `asset` | `Asset` | The stored asset. |

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `INVALID_ARGUMENT` | The request breaks a validation rule; the message names the field and the rule. |
| `INVALID_ARGUMENT` | The first message is not a `header`, a later message is a `header`, the file is empty, or the content is neither a supported image nor a font. |
| `RESOURCE_EXHAUSTED` | The file exceeds `assets.max_asset_bytes`, or the store would exceed `assets.max_total_bytes`. |

## Example

```bash
{ printf '{"header":{"id":"photo.jpg"}}\n{"chunk":"'; base64 < photo.jpg | tr -d '\n'; printf '"}'; } | grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d @ raspberrypi.local:50051 pimodash.v1.AssetService/UploadAsset
```

Response:

```json
{
  "asset": {
    "id": "photo.jpg",
    "kind": "ASSET_KIND_IMAGE",
    "mediaType": "image/png",
    "sizeBytes": "2165",
    "sha256": "0e627dd6a4dc51298d1eb50859b1290f5113cbb91c8b210225eeb76fc39c5150",
    "createdAt": "2026-12-11T00:41:57.355704766Z"
  }
}
```

## See also

[ListAssets](ListAssets), [DeleteAsset](DeleteAsset), [ShowImage](ShowImage), [Draw](Draw)
