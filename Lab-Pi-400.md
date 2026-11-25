# Lab: Pi 400

The Pi 4 family test board (BCM2711, VL805 USB 3 controller). See [Pi 400](Pi-400) for the board itself.

| Part | Setup |
|---|---|
| Board | Raspberry Pi 400 (keyboard computer, 4 GiB) |
| Boot | EEPROM network boot. The firmware, `config.txt` and U-Boot come from one TFTP directory, and Redox from another ([Network boot](Lab-Netboot)). BOOT_ORDER tries the SD card first, so a bootable card in the slot takes over. |
| Network | built-in GENET Ethernet on the lab LAN |
| Console | its own [serial adapter](Lab-Serial-consoles) and log |
| Keyboard | the built-in keyboard (USB, behind the VL805) |
| Mouse | a USB mouse stays plugged in, for USB tests |
| Screen | HDMI to a monitor for person tests. Screenshots are taken on the board itself with `vc4shot`, which reads the display controller's plane. |
| Remote shell | `devsh` on port 2323 in test images that have network |

## Display tests

Tests that drive the display need these lines in the TFTP `config.txt`, so the firmware sets up HDMI without a monitor:

```
hdmi_force_hotplug=1
hdmi_drive=2
```

1080p tests add `hdmi_group=1` and `hdmi_mode=16`. The test puts the original file back afterwards.

## Person tests

Some tests need a person at the board, for example to replug the mouse, type, or put in an SD card. The agent prepares the image first and guides the person step by step.
