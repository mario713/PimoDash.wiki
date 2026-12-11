# DeleteAsset

| Service | Kind | Full name |
| --- | --- | --- |
| [AssetService](gRPC-API-Reference#assetservice) | unary | `pimodash.v1.AssetService/DeleteAsset` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc DeleteAsset(DeleteAssetRequest) returns (DeleteAssetResponse);
```

Deletes a stored asset. Requests that refer to it afterwards fail with
`NOT_FOUND`.

## Request

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` | Asset to delete. An unknown id gives `NOT_FOUND`. |

## Response

No fields.

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `INVALID_ARGUMENT` | The request breaks a validation rule; the message names the field and the rule. |
| `NOT_FOUND` | No asset has this id. |

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d '{"id":"photo.jpg"}' raspberrypi.local:50051 pimodash.v1.AssetService/DeleteAsset
```

Response:

```json
{}
```

## See also

[UploadAsset](UploadAsset), [ListAssets](ListAssets)
