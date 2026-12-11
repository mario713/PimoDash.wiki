# SetLed

| Service | Kind | Full name |
| --- | --- | --- |
| [PeripheralService](gRPC-API-Reference#peripheralservice) | unary | `pimodash.v1.PeripheralService/SetLed` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc SetLed(SetLedRequest) returns (SetLedResponse);
```

Switches the board LED on or off and stops a running blink. Boards without an
LED answer `FAILED_PRECONDITION`.

## Request

| Field | Type | Description |
| --- | --- | --- |
| `on` | `bool` | `true` for on, `false` for off. |

## Response

No fields.

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `FAILED_PRECONDITION` | The board has no LED (7-colour models). |
| `UNAVAILABLE` | The server is shutting down. |

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d '{"on":true}' raspberrypi.local:50051 pimodash.v1.PeripheralService/SetLed
```

Response:

```json
{}
```

## See also

[BlinkLed](BlinkLed), [GetDeviceInfo](GetDeviceInfo)
