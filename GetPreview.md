# GetPreview

| Service | Kind | Full name |
| --- | --- | --- |
| [DisplayService](gRPC-API-Reference#displayservice) | unary | `pimodash.v1.DisplayService/GetPreview` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc GetPreview(GetPreviewRequest) returns (GetPreviewResponse);
```

Returns what a refresh would show now: the canvas in its own orientation,
reduced to the panel's inks. It does not touch the panel.

## Request

| Field | Type | Description |
| --- | --- | --- |
| `render` | `RenderOptions` | Dithering and saturation to preview. |

## Response

| Field | Type | Description |
| --- | --- | --- |
| `png` | `bytes` | PNG image. |
| `width` | `uint32` | Image width. |
| `height` | `uint32` | Image height. |

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `INVALID_ARGUMENT` | The request breaks a validation rule; the message names the field and the rule. |
| `INVALID_ARGUMENT` | `render.dither` or `render.saturation` is out of range. |

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" raspberrypi.local:50051 pimodash.v1.DisplayService/GetPreview | jq -r .png | base64 -d > preview.png
```

Response:

```json
{
  "png": "iVBORw0KGgoAAAANSUhEUgAA...",
  "width": 800,
  "height": 480
}
```

## See also

[Refresh](Refresh), [Draw](Draw)
