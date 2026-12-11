# ShowImage

| Service | Kind | Full name |
| --- | --- | --- |
| [DisplayService](gRPC-API-Reference#displayservice) | unary | `pimodash.v1.DisplayService/ShowImage` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc ShowImage(ShowImageRequest) returns (ShowImageResponse);
```

Replaces the canvas with one image and refreshes the full panel, in one step.
If the image cannot be loaded, the canvas is left as it was.

## Request

| Field | Type | Description |
| --- | --- | --- |
| `asset_id` | `string` | An uploaded image. Set this or `data`. |
| `data` | `bytes` | The image file inline, in any format `DrawImage` accepts. |
| `fit` | `Fit` | How the image is placed on the whole canvas. Default `FIT_CONTAIN`. |
| `background` | `Paint` | Fill behind the image. Default: white. |
| `render` | `RenderOptions` | Dithering and saturation. |
| `speed` | `Speed` | As in `Refresh`. |
| `wait` | `bool` | As in `Refresh`. |

## Response

`refresh_id` and `state`, as in `Refresh`.

grpcurl expects bytes as base64, and a photo is too long for a command-line
argument, so the request goes in on standard input:

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `INVALID_ARGUMENT` | The request breaks a validation rule; the message names the field and the rule. |
| `INVALID_ARGUMENT` | The image cannot be decoded, its format is not supported, it exceeds `display.max_image_pixels` or 32767 pixels per side, an SVG exceeds the SVG limits, or the asset is a font instead of an image. |
| `NOT_FOUND` | `asset_id` names an asset that does not exist. |
| `FAILED_PRECONDITION` | `background` uses an ink the panel does not have, or `speed` is not supported. |
| `INVALID_ARGUMENT` | `render.dither` or `render.saturation` is out of range. |
| `UNAVAILABLE` | With `wait`, the refresh failed on the panel. The daemon log has the cause. |
| `DEADLINE_EXCEEDED` | With `wait`, the client deadline ended before the refresh did. The refresh still runs. |
| `UNAVAILABLE` | The server is shutting down. |

## Example

```bash
{ printf '{"data":"'; base64 < photo.jpg | tr -d '\n'; printf '","fit":"FIT_COVER","wait":true}'; } | grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d @ raspberrypi.local:50051 pimodash.v1.DisplayService/ShowImage
```

Response:

```json
{
  "refreshId": "2",
  "state": "REFRESH_STATE_COMPLETED"
}
```

## See also

[UploadAsset](UploadAsset), [Refresh](Refresh), [Draw](Draw)
