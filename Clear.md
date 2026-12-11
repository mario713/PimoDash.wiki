# Clear

| Service | Kind | Full name |
| --- | --- | --- |
| [DisplayService](gRPC-API-Reference#displayservice) | unary | `pimodash.v1.DisplayService/Clear` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc Clear(ClearRequest) returns (ClearResponse);
```

Fills the whole canvas. Nothing changes on the glass until a refresh.

## Request

| Field | Type | Description |
| --- | --- | --- |
| `paint` | `Paint` | Fill colour. Default: white. |

## Response

No fields.

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `INVALID_ARGUMENT` | The request breaks a validation rule; the message names the field and the rule. |
| `FAILED_PRECONDITION` | A `Paint` uses an ink this panel does not have, for example `INK_ORANGE` on a Spectra 6 panel. |
| `UNAVAILABLE` | The server is shutting down. |

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d '{"paint":{"ink":"INK_WHITE"}}' raspberrypi.local:50051 pimodash.v1.DisplayService/Clear
```

Response:

```json
{}
```

## See also

[Draw](Draw), [Refresh](Refresh)
