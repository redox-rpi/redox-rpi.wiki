# Lab: network boot (TFTP)

The boards load Redox from the [build host](Lab-Build-host) over the lab LAN, so a new image needs no card swap. See [netboot.md](https://github.com/redox-rpi/redox-rpi/blob/main/docs/netboot.md) for how to set this up yourself.

## How it works

1. The board's firmware starts U-Boot: from the boot card on the Pi 3B+, from TFTP on the Pi 400.
2. U-Boot gets an address by DHCP and loads a boot script from the build host.
3. The script loads the Redox bootloader, and the bootloader loads the image (`harddrive.img.gz`) over TFTP.
4. A boot menu in U-Boot can pick another directory (for example the stable image) instead of the default.

## TFTP directories

| Directory | Content |
|---|---|
| `redox/` | the image the Pi 3B+ boots now |
| `stable/` | the current stable image (a link to a backup directory) |
| `pi400-fw/` | Pi 400 firmware, `config.txt`, U-Boot |
| `pi400/` | the image the Pi 400 boots now |
| `visit/` | nightly images for tests with a person |

Staging an image means copying `harddrive.img.gz` and `manifest.toml` into the board's directory. The manifest holds the build ID that the boot banner prints, so a test can check it booted the right image.

## HTTP

The same host serves files over HTTP: SD card images for people to write, and the list of nightly person-test images.
