# PimoDash

PimoDash is a gRPC display server for Pimoroni Inky Impression e-ink panels on Raspberry Pi.

`pimodashd` runs on the Pi and exposes the attached panel as a network display. Clients compose frames on a server-side canvas from shapes, text and images; the daemon quantises and dithers the result to the panel's ink palette and drives the refresh. The same API reports the host and board, controls the status LED and streams button events.

## Overview

```
 client (Go, Rust, Python, grpcurl, ...)
        │  gRPC  :50051  (bearer token, optional TLS)
        ▼
 pimodashd ── canvas ── renderer/ditherer ── refresh queue ── panel driver ── SPI/GPIO ── Inky Impression
                                                               └── EEPROM (I2C) for board detection
```

| Service | Purpose |
| --- | --- |
| `DeviceService` | Host, board and capability information |
| `DisplayService` | Canvas operations, refresh, preview, refresh events |
| `AssetService` | Persistent images and fonts |
| `PeripheralService` | LED control, button events |

## Key properties

- Native Go drivers for the UC8159, AC073TC1A and Spectra 6 (E640, E673, EL133UF1) controllers
- Board auto-detection from the HAT EEPROM
- Atomic draw batches, partial refresh on Spectra 6 panels, refresh speeds
- Coalescing refresh queue: one running, at most one pending
- Bearer token authentication, optional TLS 1.3 and mutual TLS
- systemd `Type=notify` service with watchdog, Debian packages for arm64 and armhf
- Mock panel for development without hardware

## Pages

- [Installation](Installation)
- [Hardware and supported models](Hardware-and-Supported-Models)
- [Configuration](Configuration)
- [gRPC API reference](gRPC-API-Reference)
- Client guides: [Go](Go-Client-Guide), [Rust](Rust-Client-Guide), [TypeScript](TypeScript-Client-Guide), [Java](Java-Client-Guide)
- [Development](Development)
- [Troubleshooting](Troubleshooting)

## Project status

The Debian package and the service have been verified on a Raspberry Pi 4 (Raspberry Pi OS 64-bit, Debian 13) with an Inky Impression 7.3" Spectra 6 attached. All panel drivers are verified byte-for-byte against reference bus traces of Pimoroni's Python library; output on the glass for each model is tracked in [Hardware and supported models](Hardware-and-Supported-Models#verification-status).
