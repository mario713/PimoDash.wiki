# WatchDisplay

| Service | Kind | Full name |
| --- | --- | --- |
| [DisplayService](gRPC-API-Reference#displayservice) | server stream | `pimodash.v1.DisplayService/WatchDisplay` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc WatchDisplay(WatchDisplayRequest) returns (stream WatchDisplayResponse);
```

Streams one event for every step of every refresh, from the moment of the
call. A client that does not read its events fast enough is disconnected with
`RESOURCE_EXHAUSTED`.

## Request

No fields.

## Response

A stream of messages; each message has an `event`, a `DisplayEvent`:

| Field | Type | Description |
| --- | --- | --- |
| `refresh_id` | `uint64` | The refresh the event belongs to. |
| `state` | `RefreshState` | The step that was reached. |
| `time` | `Timestamp` | When it happened. |
| `error` | `string` | Error text, with `REFRESH_STATE_FAILED`. |
| `superseded_by` | `uint64` | Id of the replacing request, with `REFRESH_STATE_SUPERSEDED`. |
| `duration` | `Duration` | Length of the refresh, with `REFRESH_STATE_COMPLETED`. |

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `RESOURCE_EXHAUSTED` | The client did not read its events fast enough and was disconnected. |
| `UNAVAILABLE` | The server is shutting down. |

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" raspberrypi.local:50051 pimodash.v1.DisplayService/WatchDisplay
```

Stream for a refresh that completes, then two quick requests where the second replaces the first while it waits (grpcurl prints them pretty-printed):

```json
{"event": {"refreshId": "3", "state": "REFRESH_STATE_QUEUED", "time": "2026-12-11T00:41:58.886962Z"}}
{"event": {"refreshId": "3", "state": "REFRESH_STATE_STARTED", "time": "2026-12-11T00:41:58.886967Z"}}
{"event": {"refreshId": "3", "state": "REFRESH_STATE_COMPLETED", "time": "2026-12-11T00:41:58.941483Z", "duration": "0.054515500s"}}
{"event": {"refreshId": "4", "state": "REFRESH_STATE_QUEUED", "time": "2026-12-11T00:41:58.958394Z"}}
{"event": {"refreshId": "4", "state": "REFRESH_STATE_STARTED", "time": "2026-12-11T00:41:58.958425Z"}}
{"event": {"refreshId": "5", "state": "REFRESH_STATE_QUEUED", "time": "2026-12-11T00:41:58.975476Z"}}
{"event": {"refreshId": "6", "state": "REFRESH_STATE_QUEUED", "time": "2026-12-11T00:41:58.992412Z"}}
{"event": {"refreshId": "5", "state": "REFRESH_STATE_SUPERSEDED", "time": "2026-12-11T00:41:58.992412Z", "supersededBy": "6"}}
{"event": {"refreshId": "4", "state": "REFRESH_STATE_COMPLETED", "time": "2026-12-11T00:41:59.002953Z", "duration": "0.044528084s"}}
{"event": {"refreshId": "6", "state": "REFRESH_STATE_STARTED", "time": "2026-12-11T00:41:59.002987Z"}}
{"event": {"refreshId": "6", "state": "REFRESH_STATE_COMPLETED", "time": "2026-12-11T00:41:59.044744Z", "duration": "0.041756417s"}}
```

## See also

[Refresh](Refresh), [ShowImage](ShowImage)
