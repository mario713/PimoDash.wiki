# ListAssets

| Service | Kind | Full name |
| --- | --- | --- |
| [AssetService](gRPC-API-Reference#assetservice) | unary | `pimodash.v1.AssetService/ListAssets` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc ListAssets(ListAssetsRequest) returns (ListAssetsResponse);
```

Lists the stored assets, optionally only images or only fonts.

## Request

| Field | Type | Description |
| --- | --- | --- |
| `kind` | `AssetKind` | Only assets of this kind. Default: all. |

## Response

| Field | Type | Description |
| --- | --- | --- |
| `assets` | `repeated Asset` | Ordered by id. |

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `INVALID_ARGUMENT` | The request breaks a validation rule; the message names the field and the rule. |

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d '{"kind":"ASSET_KIND_IMAGE"}' raspberrypi.local:50051 pimodash.v1.AssetService/ListAssets
```

Response:

```json
{
  "assets": [
    {
      "id": "photo.jpg",
      "kind": "ASSET_KIND_IMAGE",
      "mediaType": "image/png",
      "sizeBytes": "2165",
      "sha256": "0e627dd6a4dc51298d1eb50859b1290f5113cbb91c8b210225eeb76fc39c5150",
      "createdAt": "2026-12-11T00:41:57.355704766Z"
    }
  ]
}
```

## See also

[UploadAsset](UploadAsset), [DeleteAsset](DeleteAsset)
