# Refresh

| Service | Kind | Full name |
| --- | --- | --- |
| [DisplayService](gRPC-API-Reference#displayservice) | unary | `pimodash.v1.DisplayService/Refresh` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc Refresh(RefreshRequest) returns (RefreshResponse);
```

Puts the canvas on the glass. See [Refresh queue](gRPC-API-Reference#refresh-queue).

## Request

| Field | Type | Description |
| --- | --- | --- |
| `region` | `Rect` | Refresh only this rectangle. Spectra 6 panels only; other panels answer `FAILED_PRECONDITION`. Must lie inside the canvas. The panel may refresh a slightly larger area, because its window is aligned to a few pixels. Default: the full panel. |
| `speed` | `Speed` | `SPEED_NORMAL` (default), `SPEED_MEDIUM` or `SPEED_FAST`. Faster speeds are available on Spectra 6 panels and give weaker colours. |
| `wait` | `bool` | Return when the refresh has finished instead of when it is queued. |
| `render` | `RenderOptions` | Dithering and saturation for this refresh. |

## Response

| Field | Type | Description |
| --- | --- | --- |
| `refresh_id` | `uint64` | Id of the refresh. With `wait`, the id of the request that finally ran. |
| `state` | `RefreshState` | `REFRESH_STATE_QUEUED` without `wait`, `REFRESH_STATE_COMPLETED` with it. |

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `INVALID_ARGUMENT` | The request breaks a validation rule; the message names the field and the rule. |
| `INVALID_ARGUMENT` | `region` is empty or not inside the canvas. |
| `FAILED_PRECONDITION` | `region` or a `speed` other than `SPEED_NORMAL` on a panel that does not support it. |
| `INVALID_ARGUMENT` | `render.dither` or `render.saturation` is out of range. |
| `UNAVAILABLE` | With `wait`, the refresh failed on the panel. The daemon log has the cause. |
| `DEADLINE_EXCEEDED` | With `wait`, the client deadline ended before the refresh did. The refresh still runs. |
| `UNAVAILABLE` | The server is shutting down. |

## Example

Queue a refresh and return at once:

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" raspberrypi.local:50051 pimodash.v1.DisplayService/Refresh
```

```json
{
  "refreshId": "1",
  "state": "REFRESH_STATE_QUEUED"
}
```

Refresh and wait until the picture is on the glass:

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d '{"wait":true}' raspberrypi.local:50051 pimodash.v1.DisplayService/Refresh
```

```json
{
  "refreshId": "2",
  "state": "REFRESH_STATE_COMPLETED"
}
```

## See also

[Draw](Draw), [ShowImage](ShowImage), [WatchDisplay](WatchDisplay), [GetPreview](GetPreview)
