# Installation

## Requirements

| | |
| --- | --- |
| Target | Raspberry Pi with a 40-pin header, Raspberry Pi OS 64-bit (`arm64`) or 32-bit (`armhf`) |
| Display | Any [supported Inky Impression](Hardware-and-Supported-Models) |
| Build host | Go 1.27+, GoReleaser 2.8+ (packages), buf (code generation) |

The `armhf` build targets ARMv6 and runs on every model, including Pi Zero, Zero W and Pi 1. Check the target architecture with:

```bash
dpkg --print-architecture
```

## Debian package (recommended)

Build the packages on the build host:

```bash
git clone https://github.com/mario713/PimoDash.git
cd PimoDash
make snapshot
```

`dist/` then contains `pimodashd_<version>_arm64.deb` and `pimodashd_<version>_armhf.deb`. Copy the matching package to the Pi and install it:

```bash
scp dist/pimodashd_*_arm64.deb <user>@<pi>:
ssh <user>@<pi> 'sudo apt install ./pimodashd_*_arm64.deb'
```

The post-install script:

| Step | Detail |
| --- | --- |
| Service user | Creates the `pimodash` system user and adds it to `spi`, `i2c` and `gpio` |
| Token | Generates a random 256-bit bearer token in `/etc/pimodash/token` (`root:pimodash`, `0640`), kept across upgrades |
| Interfaces | Enables SPI and I2C through `raspi-config` |
| Overlay | Appends `dtoverlay=spi0-0cs` to `/boot/firmware/config.txt` if missing |
| Service | Enables `pimodashd.service`; starts it immediately unless a reboot is needed for the overlay |

| Installed file | Purpose |
| --- | --- |
| `/usr/bin/pimodashd` | Daemon and CLI |
| `/usr/lib/systemd/system/pimodashd.service` | systemd unit |
| `/etc/pimodash/config.yaml` | Configuration (conffile, preserved on upgrade) |
| `/var/lib/pimodash/` | State directory, asset store |
| `/usr/share/doc/pimodashd/` | Third-party notices and licences |

Reboot if the installer reports that it added the overlay:

```bash
sudo reboot
```

## Verifying the installation

```bash
pimodashd detect
systemctl status pimodashd
journalctl -u pimodashd -e
```

`detect` must name the Pi and the board. Then draw the test pattern, which shows one vertical band per ink with a white border:

```bash
sudo systemctl stop pimodashd
sudo -u pimodash pimodashd test-pattern --config /etc/pimodash/config.yaml
sudo systemctl start pimodashd
```

Finally, query the API (see [gRPC API reference](gRPC-API-Reference)):

```bash
grpcurl -plaintext -H "authorization: Bearer $(sudo cat /etc/pimodash/token)" \
  127.0.0.1:50051 pimodash.v1.DeviceService/GetDeviceInfo
```

## Manual installation

Cross-compile the binaries:

```bash
make cross
```

This produces `bin/pimodashd-linux-arm64` and `bin/pimodashd-linux-armhf`. On the Pi:

1. Enable SPI and I2C: `sudo raspi-config nonint do_spi 0` and `sudo raspi-config nonint do_i2c 0`.
2. Add `dtoverlay=spi0-0cs` to `/boot/firmware/config.txt` and reboot. The driver toggles chip select as a plain GPIO, so the kernel must not claim GPIO 8.
3. Install the binary as `/usr/bin/pimodashd`.
4. Create a system user in the `spi`, `i2c` and `gpio` groups.
5. Install `deploy/config.example.yaml` as `/etc/pimodash/config.yaml` and create a token file readable by the service user.
6. Install `deploy/pimodashd.service`, adjust `User=` if needed, then `sudo systemctl enable --now pimodashd`.

## Upgrading

Build a newer package and install it with `apt install` as above. The configuration and token are preserved.

## Uninstalling

```bash
sudo apt remove pimodashd   # keeps configuration, token and assets
sudo apt purge pimodashd    # also deletes /etc/pimodash and /var/lib/pimodash
```

SPI, I2C and the `spi0-0cs` overlay are left enabled in both cases.
