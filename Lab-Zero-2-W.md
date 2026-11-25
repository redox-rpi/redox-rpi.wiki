# Lab: Zero 2 W

The second board of the Pi 3 family (BCM2710A1, 512 MiB). See [Pi 3B+ and Zero 2 W](Pi-3B-plus) for the board itself.

| Part | Setup |
|---|---|
| Board | Raspberry Pi Zero 2 W |
| Boot | SD card with a Zero 2 W image (`--zero2w` build) |
| Network | a USB hub with an RTL8153 Ethernet adapter on the lab LAN |
| Console | its own [serial adapter](Lab-Serial-consoles) and log |

The Zero 2 W has no Ethernet of its own, so the network path goes through USB. Release checks include a boot on this board.
