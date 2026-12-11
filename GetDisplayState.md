# GetDisplayState

| Service | Kind | Full name |
| --- | --- | --- |
| [DisplayService](gRPC-API-Reference#displayservice) | unary | `pimodash.v1.DisplayService/GetDisplayState` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc GetDisplayState(GetDisplayStateRequest) returns (GetDisplayStateResponse);
```

Returns the current orientation, canvas size and border, and the state of the
refresh queue.

## Request

No fields.

## Response

`state`, a `DisplayState`:

| Field | Type | Description |
| --- | --- | --- |
| `rotation` | `Rotation` | Current rotation. |
| `flip_horizontal` | `bool` | Canvas mirrored left to right. |
| `flip_vertical` | `bool` | Canvas mirrored top to bottom. |
| `canvas_width`, `canvas_height` | `uint32` | Canvas size in the current orientation. |
| `border` | `Ink` | Border ink. |
| `refreshing` | `bool` | A refresh is running. |
| `refresh_pending` | `bool` | A refresh is waiting. |
| `last_refresh_id` | `uint64` | Id of the last successful refresh, 0 if none. |
| `last_refresh_time` | `Timestamp` | When it ended. |

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" raspberrypi.local:50051 pimodash.v1.DisplayService/GetDisplayState
```

Response:

```json
{
  "state": {
    "rotation": "ROTATION_0",
    "canvasWidth": 800,
    "canvasHeight": 480,
    "border": "INK_WHITE",
    "lastRefreshId": "2",
    "lastRefreshTime": "2026-12-11T00:41:57.318396Z"
  }
}
```

## See also

[Refresh](Refresh), [SetOrientation](SetOrientation), [WatchDisplay](WatchDisplay)
