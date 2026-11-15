# Hardware

What we know about the Raspberry Pi boards Redox runs on, or will run on: chips, address maps, boot, clocks, power and peripherals. This is mostly working knowledge for developers; for what works in Redox, see the overview on [Home](Home).

The facts come from public documents, the Linux devicetree and our own measurements on the lab's boards (rows in [pi-tests](https://github.com/redox-rpi/pi-tests)).

| Board | Chip | Page |
|---|---|---|
| Raspberry Pi 3 Model B+ (and Zero 2 W, its close relative) | BCM2837B0 | [Pi 3B+](Pi-3B-plus) |
| Raspberry Pi 400 | BCM2711 | [Pi 400](Pi-400) |
| Raspberry Pi 5, Compute Module 5 | BCM2712 + RP1 | [Pi 5 and CM5](Pi-5) |

Inside the chip:
- [VideoCore IV](VideoCore-IV): the VPU that boots the Pi and the GPU with the display, and our projects for both

Firmware:
- Broadcom's closed firmware files, one page each: [Broadcom](https://github.com/redox-rpi/rpi-open-firmware/wiki/Broadcom) (rpi-open-firmware wiki)
- Our own open firmware and which models it reaches: [rpi-open-firmware wiki](https://github.com/redox-rpi/rpi-open-firmware/wiki), [models](https://github.com/redox-rpi/rpi-open-firmware/wiki/Models)
