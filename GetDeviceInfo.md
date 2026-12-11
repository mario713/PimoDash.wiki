# GetDeviceInfo

| Service | Kind | Full name |
| --- | --- | --- |
| [DeviceService](gRPC-API-Reference#deviceservice) | unary | `pimodash.v1.DeviceService/GetDeviceInfo` |

Shared types such as `Paint`, `Rect` and `RenderOptions`, and the enums, are described under [Common types](gRPC-API-Reference#common-types). Authentication and general error codes: [Connecting](gRPC-API-Reference#connecting).

## Signature

```protobuf
rpc GetDeviceInfo(GetDeviceInfoRequest) returns (GetDeviceInfoResponse);
```

Returns what the daemon runs on and what it drives.

## Request

No fields.

## Response

| Field | Type | Description |
| --- | --- | --- |
| `host` | `HostInfo` | The Raspberry Pi. |
| `display` | `DisplayInfo` | The panel. |
| `capabilities` | `Capabilities` | What the board supports. |
| `service` | `ServiceInfo` | The daemon. |

`HostInfo`:

| Field | Type | Description |
| --- | --- | --- |
| `model` | `string` | Pi model, for example `Raspberry Pi 4 Model B Rev 1.5`. |
| `revision` | `string` | Revision code. |
| `soc` | `string` | System on chip, for example `BCM2711`. |
| `serial` | `string` | Serial number. |
| `memory_total_bytes` | `uint64` | Installed memory. |
| `os` | `string` | Operating system name and version. |
| `kernel` | `string` | Kernel release. |
| `architecture` | `string` | CPU architecture, for example `arm64`. |
| `hostname` | `string` | Host name. |
| `cpu_temperature_celsius` | `optional double` | CPU temperature, when the Pi reports it. |

`DisplayInfo`:

| Field | Type | Description |
| --- | --- | --- |
| `model` | `string` | Model key, for example `impression-7.3-spectra6`. |
| `name` | `string` | Display name. |
| `controller` | `string` | Panel controller. |
| `width`, `height` | `uint32` | Native resolution. |
| `palette` | `repeated PaletteEntry` | Every ink with its ideal (`nominal`) and real (`measured`) `Rgb` colour. |
| `detection_source` | `DetectionSource` | `DETECTION_SOURCE_EEPROM`, `DETECTION_SOURCE_CONFIG` (from `display.model`) or `DETECTION_SOURCE_MOCK`. |
| `eeprom_variant` | `optional uint32` | Variant number from the EEPROM. |
| `eeprom_variant_name` | `string` | Variant name from the EEPROM. |
| `pcb_revision` | `string` | Board revision from the EEPROM. |
| `eeprom_written_at` | `string` | Programming date from the EEPROM. |

The EEPROM fields are set only when the EEPROM was read.

`Capabilities`:

| Field | Type | Description |
| --- | --- | --- |
| `led` | `bool` | The board has an LED. |
| `buttons` | `repeated Button` | Available buttons. |
| `partial_refresh` | `bool` | `Refresh` accepts a `region`. |
| `speeds` | `repeated Speed` | Accepted refresh speeds. |
| `border_inks` | `repeated Ink` | Inks accepted by `SetBorder`. |

`ServiceInfo`:

| Field | Type | Description |
| --- | --- | --- |
| `version` | `string` | Daemon version. |
| `api_version` | `string` | API version. |
| `commit` | `string` | Source commit. |
| `go_version` | `string` | Go version the daemon was built with. |

## Errors

| Code | When |
| --- | --- |
| `UNAUTHENTICATED` | The bearer token is missing or wrong. |

## Example

```bash
grpcurl -plaintext -H "authorization: Bearer $TOKEN" raspberrypi.local:50051 pimodash.v1.DeviceService/GetDeviceInfo
```

Response:

```json
{
  "host": {
    "model": "Raspberry Pi 4 Model B Rev 1.5",
    "revision": "…",
    "soc": "BCM2711",
    "architecture": "arm64",
    "hostname": "raspberrypi",
    "…": "…"
  },
  "display": {
    "model": "impression-7.3-spectra6",
    "name": "Inky Impression 7.3\" (Spectra 6)",
    "controller": "E673",
    "width": 800,
    "height": 480,
    "palette": [
      {
        "ink": "INK_WHITE",
        "nominal": {
          "red": 255,
          "green": 255,
          "blue": 255
        },
        "measured": {
          "red": 161,
          "green": 164,
          "blue": 165
        }
      },
      {
        "…": "one entry per ink"
      }
    ],
    "detectionSource": "DETECTION_SOURCE_MOCK"
  },
  "capabilities": {
    "led": true,
    "buttons": [
      "BUTTON_A",
      "BUTTON_B",
      "BUTTON_C",
      "BUTTON_D"
    ],
    "partialRefresh": true,
    "speeds": [
      "SPEED_NORMAL",
      "SPEED_MEDIUM",
      "SPEED_FAST"
    ],
    "borderInks": [
      "INK_BLACK",
      "INK_WHITE",
      "INK_YELLOW",
      "INK_RED",
      "INK_BLUE",
      "INK_GREEN"
    ]
  },
  "service": {
    "version": "dev",
    "apiVersion": "pimodash.v1",
    "commit": "unknown",
    "goVersion": "go1.27.1"
  }
}
```

## See also

[GetDisplayState](GetDisplayState)
