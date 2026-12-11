# Troubleshooting

Start with the service state and the journal:

```bash
systemctl status pimodashd
journalctl -u pimodashd -e
pimodashd detect
```

Set `log.level: debug` in `/etc/pimodash/config.yaml` and restart the service for per-refresh detail.

## Board detection

| Symptom | Cause | Fix |
| --- | --- | --- |
| `detect` ends with `no Inky board identified`; service logs a warning and runs on the mock panel | EEPROM unreadable over I2C | Power off and reseat the HAT fully on the header. Check I2C is enabled (`sudo raspi-config nonint do_i2c 0`) and that `i2cdetect -y 1` shows `50`. |
| `GetDeviceInfo` reports `detection_source: MOCK` | Same as above | Same as above, or set `display.model` explicitly |
| Daemon refuses to start with an unknown model | Invalid `display.model` | Use a key from [Hardware and supported models](Hardware-and-Supported-Models) |

## Start-up errors

| Message | Fix |
| --- | --- |
| Mentions `dtoverlay=spi0-0cs` | Add the overlay to `/boot/firmware/config.txt` and reboot |
| Permission denied on `/dev/spidev0.0`, `/dev/i2c-1` or GPIO | Service user must be in the `spi`, `i2c` and `gpio` groups |
| Unknown configuration key | A misspelt key in the YAML file or a stray `PIMODASH_*` variable; unknown keys are rejected |
| Token mode without a token | Set `server.auth.token_file` or `server.auth.token` |
| Asset directory contains an invalid file | Every file in `assets.dir` must be a valid image or font named with a valid asset id; remove the stray file |

## Refreshes

| Symptom | Cause / fix |
| --- | --- |
| Refresh always takes exactly the timeout (40 s on 7.3" Spectra 6, 65 s on 13.3") | Busy line not seen; the picture is still correct. Check HAT seating. |
| `panel did not release its busy line before the refresh timeout` | Busy line held low. Check seating and that nothing else drives GPIO 17. |
| Refresh succeeds but the glass never changes | Check the ribbon cable between the driver board and the panel. |
| Bands of the test pattern in the wrong order, mirrored or rotated | Driver transform bug; open an issue with the model key and a photo. |
| `FAILED_PRECONDITION` on `Refresh` | Partial refresh or non-`NORMAL` speed on a 7-colour panel, or an ink the panel does not have |
| Refresh call returns `QUEUED` and the picture appears later | Expected without `wait: true`; refreshes are queued and coalesced |
| Requests replaced with `SUPERSEDED` | A newer refresh request replaced the pending one; its picture includes the earlier request's area |

## Clients

| Error | Cause |
| --- | --- |
| `UNAUTHENTICATED` | Missing or wrong `authorization: Bearer <token>` metadata. Reflection also requires the token. |
| `INVALID_ARGUMENT` | Request violates a validation rule; the message names the field and rule |
| `RESOURCE_EXHAUSTED` | Asset size or quota exceeded, or a watch stream fell behind |
| `UNAVAILABLE` | Panel refresh failed or the server is shutting down |
| `DEADLINE_EXCEEDED` on `Refresh` with `wait: true` | Client deadline shorter than the refresh; allow at least 90 s |

## Buttons and LED

| Symptom | Fix |
| --- | --- |
| No events from `WatchButtons` | Check while pressing; on the 13.3" board button C is GPIO 25 |
| `FAILED_PRECONDITION` on `SetLed` | The board has no LED (7-colour models) |
