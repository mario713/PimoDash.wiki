# WatchButtons

| Service | Kind | Full name |
| --- | --- | --- |
| [PeripheralService](gRPC-API-Reference#peripheralservice) | server stream | `pimodash.v1.PeripheralService/WatchButtons` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc WatchButtons(WatchButtonsRequest) returns (stream WatchButtonsResponse);
```

Streams a press and a release event for every press of the buttons A to D, from
the moment of the call. A client that does not read its events fast enough is
disconnected with `RESOURCE_EXHAUSTED`.

## Request

No fields.

## Response

A stream of messages; each message has an `event`, a `ButtonEvent`:

| Field | Type | Description |
| --- | --- | --- |
| `button` | `Button` | Which button. |
| `action` | `ButtonAction` | `BUTTON_ACTION_PRESSED` or `BUTTON_ACTION_RELEASED`. |
| `time` | `Timestamp` | When the edge was seen. |

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `RESOURCE_EXHAUSTED` | The client did not read its events fast enough and was disconnected. |
| `UNAVAILABLE` | The server is shutting down. |

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" raspberrypi.local:50051 pimodash.v1.PeripheralService/WatchButtons
```

Stream, one message per line (grpcurl prints them pretty-printed):

```json
{"event":{"button":"BUTTON_A","action":"BUTTON_ACTION_PRESSED","time":"2026-12-11T00:41:58.886962Z"}}
{"event":{"button":"BUTTON_A","action":"BUTTON_ACTION_RELEASED","time":"2026-12-11T00:41:59.121530Z"}}
```

## See also

[GetDeviceInfo](GetDeviceInfo), [SetLed](SetLed)
