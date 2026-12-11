# SetBorder

| Service | Kind | Full name |
| --- | --- | --- |
| [DisplayService](gRPC-API-Reference#displayservice) | unary | `pimodash.v1.DisplayService/SetBorder` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc SetBorder(SetBorderRequest) returns (SetBorderResponse);
```

Sets the ink of the panel's border. It takes effect with the next refresh.

## Request

| Field | Type | Description |
| --- | --- | --- |
| `ink` | `Ink` | Required. Must be in `Capabilities.border_inks`. |

## Response

No fields.

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `INVALID_ARGUMENT` | The request breaks a validation rule; the message names the field and the rule. |
| `FAILED_PRECONDITION` | The ink is not in `Capabilities.border_inks`. |
| `UNAVAILABLE` | The server is shutting down. |

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d '{"ink":"INK_BLACK"}' raspberrypi.local:50051 pimodash.v1.DisplayService/SetBorder
```

Response:

```json
{}
```

## See also

[Refresh](Refresh), [GetDeviceInfo](GetDeviceInfo)
