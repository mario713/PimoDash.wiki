# SetOrientation

| Service | Kind | Full name |
| --- | --- | --- |
| [DisplayService](gRPC-API-Reference#displayservice) | unary | `pimodash.v1.DisplayService/SetOrientation` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc SetOrientation(SetOrientationRequest) returns (SetOrientationResponse);
```

Sets the rotation and mirroring of the canvas. Changing the orientation clears
the canvas to white. The orientation at start-up comes from the configuration;
a change made through the API lasts until the daemon restarts.

## Request

| Field | Type | Description |
| --- | --- | --- |
| `rotation` | `Rotation` | Required. How far the panel is turned clockwise from its native landscape position. At `ROTATION_90` the top of the canvas is the edge that is on the left in the native position. |
| `flip_horizontal` | `bool` | Mirror left to right, as the viewer sees it. |
| `flip_vertical` | `bool` | Mirror top to bottom, as the viewer sees it. |

## Response

| Field | Type | Description |
| --- | --- | --- |
| `canvas_width` | `uint32` | New canvas width. |
| `canvas_height` | `uint32` | New canvas height. |

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `INVALID_ARGUMENT` | The request breaks a validation rule; the message names the field and the rule. |
| `UNAVAILABLE` | The server is shutting down. |

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d '{"rotation":"ROTATION_90"}' raspberrypi.local:50051 pimodash.v1.DisplayService/SetOrientation
```

Response:

```json
{
  "canvasWidth": 480,
  "canvasHeight": 800
}
```

## See also

[GetDisplayState](GetDisplayState), [Draw](Draw)
