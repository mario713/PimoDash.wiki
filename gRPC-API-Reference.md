# gRPC API reference

The contract is the protobuf package `pimodash.v1` in `proto/pimodash/v1`. The
proto files carry no comments, so this page is the description of every call.
Generated Go code is in `gen/go/pimodash/v1`; other languages generate their
client from the same files with `buf generate` or `protoc`.

## Connecting

| Topic | Behaviour |
| --- | --- |
| Address | `server.listen`, by default TCP port 50051 on every interface. A Unix socket is possible, see [Configuration](Configuration). |
| Authentication | With `server.auth.mode: token` every call carries the metadata `authorization: Bearer <token>`. A missing or wrong token gives `UNAUTHENTICATED`. Only the health service is open. |
| TLS | Off unless a certificate is configured. With TLS the server accepts TLS 1.3 only. With a client CA configured, clients must present a certificate. |
| Health | The standard `grpc.health.v1.Health` service reports `SERVING` for the server and for each service. |
| Reflection | On by default, so `grpcurl` and `buf curl` work without the proto files. It needs the token like any other call. |
| Message size | Requests larger than `server.max_message_bytes` (16 MiB by default) are rejected. Upload larger images and fonts as assets. |
| Validation | Every request is checked against the rules in the proto files before it runs. A violation gives `INVALID_ARGUMENT` with the field and the rule. |

The token is checked before the request body is read, so a caller without the
token cannot make the daemon decode anything.

The examples on this page run on another machine and keep the token in a shell
variable. Fetch it once from the Pi, with your own user name in place of
`<user>`:

```bash
TOKEN=$(ssh <user>@raspberrypi.local sudo cat /etc/pimodash/token)
```

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" raspberrypi.local:50051 pimodash.v1.DeviceService/GetDeviceInfo
```

## Error codes

| Code | Meaning |
| --- | --- |
| `INVALID_ARGUMENT` | The request is malformed: a rule in the proto files is violated, a region lies outside the canvas, an image or font cannot be decoded, an asset has the wrong kind. |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |
| `NOT_FOUND` | The asset does not exist. |
| `FAILED_PRECONDITION` | The request is well formed but this board cannot do it: an ink the panel does not have, a partial refresh or a speed the panel does not support, an LED call on a board without an LED. |
| `RESOURCE_EXHAUSTED` | An asset exceeds `assets.max_asset_bytes`, the store exceeds `assets.max_total_bytes`, or a watch stream fell too far behind. |
| `UNAVAILABLE` | The panel refresh failed, or the server is shutting down. Watch streams end with this code at shutdown. |
| `CANCELLED`, `DEADLINE_EXCEEDED` | The client gave up. Drawing that had not finished is not applied. A refresh that was already queued still runs. |
| `INTERNAL` | A bug or an unexpected system error. The reply only says `internal error`; the daemon's log has the cause. |

## Conventions

Field names below are the proto names. In JSON, as used by grpcurl, they are
written in lowerCamelCase (`refresh_id` becomes `refreshId`), enum values are
written by name (`"INK_RED"`), `bytes` are base64 strings, and 64-bit integers
are strings. A field that is not set takes its default: `0`, `false`, an empty
string, or the `_UNSPECIFIED` enum value; grpcurl leaves such fields out of
its output, so black is printed as `{}`. "Required" means the request is
rejected with `INVALID_ARGUMENT` when the field is missing.

## Concepts

### Canvas

The daemon keeps one canvas in memory. Drawing calls change the canvas;
nothing reaches the glass until a refresh. The canvas starts white, and it is
not saved across restarts.

Coordinates are pixels, with the origin in the top left corner, x to the right
and y downwards. The canvas has the panel's resolution in the current
orientation: 800 x 480 on a 7.3" panel at rotation 0, 480 x 800 at rotation 90.
Shapes may extend beyond the canvas; the part outside is cut off.

### Paint and inks

A `Paint` is either an `ink` or an `rgb` colour.

- An ink is one of the panel's own colours: black, white, yellow, red, blue and
  green on Spectra 6 panels, plus orange on 7-colour panels. Pixels painted
  with an ink always come out as exactly that ink. An ink the panel does not
  have gives `FAILED_PRECONDITION`.
- An RGB colour is reproduced by dithering between the panel's inks at refresh
  time.

### Rendering options

`RenderOptions` control how the canvas is turned into inks. They appear on
`Refresh`, `ShowImage` and `GetPreview`.

| Field | Meaning |
| --- | --- |
| `dither` | `DITHER_FLOYD_STEINBERG`, `DITHER_ATKINSON`, `DITHER_BAYER` or `DITHER_NONE` (nearest ink). Unset uses `display.dither` from the configuration. |
| `saturation` | 0 to 1. It blends the palette used for colour matching between the ideal ink colours (0) and the colours the inks really have (1), as in Pimoroni's library. Unset uses `display.saturation`. |

### Refresh queue

A refresh of an e-ink panel takes between a few seconds and about a minute, so
refreshes are queued:

- One refresh runs at a time. At most one more waits.
- A new request replaces the waiting one. The replaced request is reported as
  `SUPERSEDED`, and the new one shows everything the replaced one would have
  shown: if either asked for the full panel the result is a full refresh,
  otherwise the regions are merged into their bounding box.
- The picture is taken from the canvas at the moment of the request, so later
  drawing does not leak into a refresh that is already queued.
- After a refresh ends, the next one starts no sooner than
  `display.min_refresh_interval` later.

Every request gets a `refresh_id`. With `wait: false` the call returns at once
with state `QUEUED`. With `wait: true` it returns when the picture is on the
glass, with state `COMPLETED`; if the request was superseded on the way, the
call follows its replacement and returns the replacement's `refresh_id`. A
failed refresh makes a waiting call fail with `UNAVAILABLE`. A refresh on the
13.3" panel can take over a minute, so set client deadlines accordingly.

## Common types

### Point

| Field | Type | Description |
| --- | --- | --- |
| `x` | `int32` | Horizontal position in pixels, -32768 to 32767. |
| `y` | `int32` | Vertical position in pixels, -32768 to 32767. |

### Rect

| Field | Type | Description |
| --- | --- | --- |
| `x` | `int32` | Left edge, -32768 to 32767. |
| `y` | `int32` | Top edge, -32768 to 32767. |
| `width` | `uint32` | Width in pixels, 1 to 32767. |
| `height` | `uint32` | Height in pixels, 1 to 32767. |

### Rgb

| Field | Type | Description |
| --- | --- | --- |
| `red` | `uint32` | 0 to 255. |
| `green` | `uint32` | 0 to 255. |
| `blue` | `uint32` | 0 to 255. |

### Paint

Exactly one of:

| Field | Type | Description |
| --- | --- | --- |
| `ink` | `Ink` | One of the panel's inks. Pixels come out as exactly this ink. |
| `rgb` | `Rgb` | Any colour, dithered between the inks at refresh time. |

### Stroke

| Field | Type | Description |
| --- | --- | --- |
| `paint` | `Paint` | Required. |
| `width` | `float` | Line width in pixels, above 0 and at most 1024, centred on the outline. |

### RenderOptions

| Field | Type | Description |
| --- | --- | --- |
| `dither` | `Dither` | Dithering algorithm. Unset uses `display.dither`. |
| `saturation` | `optional float` | 0 to 1. Unset uses `display.saturation`. |

### Enums

| Enum | Values |
| --- | --- |
| `Ink` | `INK_BLACK`, `INK_WHITE`, `INK_YELLOW`, `INK_RED`, `INK_BLUE`, `INK_GREEN`, `INK_ORANGE` (7-colour panels only) |
| `Fit` | `FIT_CONTAIN` (default), `FIT_COVER`, `FIT_STRETCH`, `FIT_NONE` |
| `Dither` | `DITHER_FLOYD_STEINBERG`, `DITHER_ATKINSON`, `DITHER_BAYER`, `DITHER_NONE` |
| `Rotation` | `ROTATION_0`, `ROTATION_90`, `ROTATION_180`, `ROTATION_270` |
| `Speed` | `SPEED_NORMAL` (default), `SPEED_MEDIUM`, `SPEED_FAST` |
| `Button` | `BUTTON_A`, `BUTTON_B`, `BUTTON_C`, `BUTTON_D` |
| `RefreshState` | `REFRESH_STATE_QUEUED`, `REFRESH_STATE_STARTED`, `REFRESH_STATE_COMPLETED`, `REFRESH_STATE_FAILED`, `REFRESH_STATE_SUPERSEDED` |

## DeviceService

| RPC | Kind | Description |
| --- | --- | --- |
| [GetDeviceInfo](GetDeviceInfo) | unary | Returns what the daemon runs on and what it drives. |

## DisplayService

| RPC | Kind | Description |
| --- | --- | --- |
| [GetDisplayState](GetDisplayState) | unary | Returns the current orientation, canvas size and border, and the state of the refresh queue. |
| [Clear](Clear) | unary | Fills the whole canvas. |
| [Draw](Draw) | unary | Applies operations to the canvas, in order. |
| [Refresh](Refresh) | unary | Puts the canvas on the glass. |
| [ShowImage](ShowImage) | unary | Replaces the canvas with one image and refreshes the full panel, in one step. |
| [SetOrientation](SetOrientation) | unary | Sets the rotation and mirroring of the canvas. |
| [SetBorder](SetBorder) | unary | Sets the ink of the panel's border. |
| [GetPreview](GetPreview) | unary | Returns what a refresh would show now: the canvas in its own orientation, reduced to the panel's inks. |
| [WatchDisplay](WatchDisplay) | server stream | Streams one event for every step of every refresh, from the moment of the call. |

## AssetService

Assets are images and fonts kept on the Pi, so that requests can refer to them
by id instead of sending the bytes every time. They survive restarts.

An id is 1 to 64 characters from `a-z`, `0-9`, `.`, `_` and `-`, starting with
a letter or digit.

`Asset`:

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` | Asset id. |
| `kind` | `AssetKind` | `ASSET_KIND_IMAGE` or `ASSET_KIND_FONT`. |
| `media_type` | `string` | Detected media type, for example `image/png`. |
| `size_bytes` | `uint64` | File size. |
| `sha256` | `string` | SHA-256 of the file, hex encoded. |
| `created_at` | `Timestamp` | When it was stored. |

| RPC | Kind | Description |
| --- | --- | --- |
| [UploadAsset](UploadAsset) | client stream | Stores an image or a font on the Pi under an id. |
| [ListAssets](ListAssets) | unary | Lists the stored assets, optionally only images or only fonts. |
| [DeleteAsset](DeleteAsset) | unary | Deletes a stored asset. |

## PeripheralService

| RPC | Kind | Description |
| --- | --- | --- |
| [SetLed](SetLed) | unary | Switches the board LED on or off and stops a running blink. |
| [BlinkLed](BlinkLed) | unary | Starts blinking in the background and returns at once. |
| [WatchButtons](WatchButtons) | server stream | Streams a press and a release event for every press of the buttons A to D, from the moment of the call. |

## Examples

Draw a headline and refresh:

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d '{"ops":[{"rect":{"bounds":{"x":0,"y":0,"width":800,"height":120},"fill":{"ink":"INK_BLUE"}}},{"text":{"text":"Good morning","position":{"x":400,"y":60},"size":64,"paint":{"ink":"INK_WHITE"},"horizontalAlign":"HORIZONTAL_ALIGN_CENTER","verticalAlign":"VERTICAL_ALIGN_MIDDLE","font":{"builtin":"BUILTIN_FONT_BOLD"}}}]}' raspberrypi.local:50051 pimodash.v1.DisplayService/Draw
```

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d '{"wait":true}' raspberrypi.local:50051 pimodash.v1.DisplayService/Refresh
```

Show a photo in one call. grpcurl expects bytes as base64, and a photo is too
long for a command-line argument, so the request goes in on standard input:

```bash
{ printf '{"data":"'; base64 < photo.jpg | tr -d '\n'; printf '","fit":"FIT_COVER","wait":true}'; } | grpcurl -plaintext -H "authorization: Bearer $TOKEN" -d @ raspberrypi.local:50051 pimodash.v1.DisplayService/ShowImage
```

Follow refreshes and buttons:

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" raspberrypi.local:50051 pimodash.v1.DisplayService/WatchDisplay
```

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" raspberrypi.local:50051 pimodash.v1.PeripheralService/WatchButtons
```
