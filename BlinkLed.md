# BlinkLed

| Service | Kind | Full name |
| --- | --- | --- |
| [PeripheralService](gRPC-API-Reference#peripheralservice) | unary | `pimodash.v1.PeripheralService/BlinkLed` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc BlinkLed(BlinkLedRequest) returns (BlinkLedResponse);
```

Starts blinking in the background and returns at once. The LED stays off
afterwards.

## Request

| Field | Type | Description |
| --- | --- | --- |
| `on_time` | `Duration` | Required. 10 ms to 1 hour. |
| `off_time` | `Duration` | Required. 10 ms to 1 hour. |
| `count` | `uint32` | Number of blinks, at most 100000. 0 blinks until the next `SetLed` or `BlinkLed`. |

## Response

No fields.

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `INVALID_ARGUMENT` | The request breaks a validation rule; the message names the field and the rule. |
| `FAILED_PRECONDITION` | The board has no LED (7-colour models). |
| `UNAVAILABLE` | The server is shutting down. |

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d '{"onTime":"0.2s","offTime":"0.3s","count":5}' raspberrypi.local:50051 pimodash.v1.PeripheralService/BlinkLed
```

Response:

```json
{}
```

## See also

[SetLed](SetLed)
