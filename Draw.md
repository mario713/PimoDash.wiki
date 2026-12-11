# Draw

| Service | Kind | Full name |
| --- | --- | --- |
| [DisplayService](gRPC-API-Reference#displayservice) | unary | `pimodash.v1.DisplayService/Draw` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc Draw(DrawRequest) returns (DrawResponse);
```

Applies operations to the canvas, in order. The call is atomic: if any
operation fails, the canvas is left exactly as it was. Nothing changes on the
glass until a refresh.

## Request

| Field | Type | Description |
| --- | --- | --- |
| `ops` | `repeated DrawOp` | 1 to 1024 operations. Each sets exactly one of `rect`, `ellipse`, `line`, `polygon`, `text`, `image`. |
| `antialias` | `bool` | Smooth edges. Default `false`: hard edges, so shapes and text painted with an ink use only that ink. With `true` the in-between colours are dithered at refresh time, which looks softer but adds speckles around text on a panel with few inks. |

Shapes may extend beyond the canvas; the part outside is cut off. `rect`,
`ellipse` and `polygon` need `fill`, `stroke` or both.

`rect` (`DrawRect`):

| Field | Type | Description |
| --- | --- | --- |
| `bounds` | `Rect` | Required. |
| `fill` | `Paint` | Interior colour. |
| `stroke` | `Stroke` | Outline. |
| `corner_radius` | `float` | Rounded corners, 0 to 16384. |

`ellipse` (`DrawEllipse`):

| Field | Type | Description |
| --- | --- | --- |
| `bounds` | `Rect` | Required. The ellipse fills this rectangle. |
| `fill` | `Paint` | Interior colour. |
| `stroke` | `Stroke` | Outline. |

`line` (`DrawLine`):

| Field | Type | Description |
| --- | --- | --- |
| `points` | `repeated Point` | 2 to 4096 points, joined into a polyline. |
| `stroke` | `Stroke` | Required. |

`polygon` (`DrawPolygon`):

| Field | Type | Description |
| --- | --- | --- |
| `points` | `repeated Point` | 3 to 4096 points, closed automatically. |
| `fill` | `Paint` | Interior colour. |
| `stroke` | `Stroke` | Outline. |

`text` (`DrawText`):

| Field | Type | Description |
| --- | --- | --- |
| `text` | `string` | Required, at most 16384 bytes. A line feed starts a new line. |
| `position` | `Point` | Required. The anchor point. |
| `font` | `Font` | `builtin` (`BUILTIN_FONT_REGULAR`, `_BOLD`, `_ITALIC`, `_BOLD_ITALIC`, `_MONO`, `_MONO_BOLD`, the Go font family) or `asset_id` of an uploaded TrueType or OpenType font. Default: built-in regular. |
| `size` | `float` | Required. Font size in pixels, above 0 and at most 2048. |
| `paint` | `Paint` | Required. Text colour. |
| `horizontal_align` | `HorizontalAlign` | Where the anchor sits horizontally: `HORIZONTAL_ALIGN_LEFT` (default), `_CENTER`, `_RIGHT`. |
| `vertical_align` | `VerticalAlign` | Where the anchor sits vertically in the block of lines: `VERTICAL_ALIGN_TOP` (default), `_MIDDLE`, `_BOTTOM`. |
| `max_width` | `float` | When above 0, wrap lines at word boundaries to this width in pixels. |
| `line_spacing` | `float` | Multiplier of the font's line height, 0 to 10. Default 1. |

Text whose glyphs would cover more than 67,108,864 pixels in one operation is
rejected.

`image` (`DrawImage`):

| Field | Type | Description |
| --- | --- | --- |
| `asset_id` | `string` | An uploaded image. Set this or `data`. |
| `data` | `bytes` | The image file inline. PNG, JPEG, GIF (first frame), BMP, TIFF, WebP and SVG are accepted. |
| `dest` | `Rect` | Where to place the image. Default: the whole canvas. |
| `fit` | `Fit` | `FIT_CONTAIN` (default) scales to fit inside `dest`, `FIT_COVER` fills `dest` and crops, `FIT_STRETCH` ignores the aspect ratio, `FIT_NONE` keeps the original size. The image is centred in `dest` and never drawn outside it. |

Images larger than `display.max_image_pixels`, or with a side longer than
32767 pixels, are rejected. Transparent parts of an image leave the canvas as
it was.

SVG images are drawn within fixed limits. One that goes beyond them is
rejected with `INVALID_ARGUMENT`:

- Text is not drawn. The `text`, `tspan` and `textPath` elements are left out,
  so convert text to paths before sending the file.
- The markup may weigh up to 8 MiB. Every element counts as at least 64 bytes,
  and whatever `use` elements and style rules repeat counts each time it is
  repeated.
- `use` elements must not refer to each other in a circle.
- A dash pattern may have up to 32 lengths, each from 0 to 262144.
- One drawing may have up to 4,194,304 path segments, and may paint about 512
  times the area it is drawn at. Gradients count for more than plain colours,
  and whether a file is too complex can depend on the size it is drawn at.

## Response

No fields.

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `INVALID_ARGUMENT` | The request breaks a validation rule; the message names the field and the rule. |
| `INVALID_ARGUMENT` | An operation cannot be drawn: the message starts with `op <n>:` and names the problem, for example text too large, a font that cannot be parsed, or a bad image. |
| `NOT_FOUND` | `asset_id` names an asset that does not exist. |
| `INVALID_ARGUMENT` | The image cannot be decoded, its format is not supported, it exceeds `display.max_image_pixels` or 32767 pixels per side, an SVG exceeds the SVG limits, or the asset is a font instead of an image. |
| `FAILED_PRECONDITION` | A `Paint` uses an ink this panel does not have, for example `INK_ORANGE` on a Spectra 6 panel. |
| `UNAVAILABLE` | The server is shutting down. |

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d '{"ops":[{"rect":{"bounds":{"x":20,"y":20,"width":200,"height":100},"fill":{"ink":"INK_YELLOW"},"stroke":{"paint":{"ink":"INK_BLACK"},"width":4}}}]}' raspberrypi.local:50051 pimodash.v1.DisplayService/Draw
```

Response:

```json
{}
```

## See also

[Clear](Clear), [Refresh](Refresh), [UploadAsset](UploadAsset), [GetPreview](GetPreview)
