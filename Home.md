# redox-rpi wiki

This wiki collects what the [redox-rpi](https://github.com/redox-rpi/redox-rpi) project knows about the hardware of the Raspberry Pi boards it runs on, or plans to run on. That includes chips, address maps, boot, clocks, power and peripherals.

The facts come from public documents, the Linux devicetree and our own measurements on the lab's boards (rows in [pi-tests](https://github.com/redox-rpi/pi-tests)). The wiki is documentation, not plans. Plans live in the [issues](https://github.com/redox-rpi/redox-rpi/issues) and in the repository's `docs/`.

## Boards

| Board | Chip | Page |
|---|---|---|
| Raspberry Pi 3 Model B+ | BCM2837B0 | [Pi 3B+](Pi-3B-plus) |
| Raspberry Pi 400 | BCM2711 | [Pi 400](Pi-400) |
| Raspberry Pi 5, Compute Module 5 | BCM2712 + RP1 | [Pi 5 and CM5](Pi-5) |

## Elsewhere

- Broadcom's closed firmware files, one page each: [rpi-open-firmware docs/broadcom](https://github.com/redox-rpi/rpi-open-firmware/blob/redox-rpi/docs/broadcom/README.md)
- Our own open firmware: [rpi-open-firmware docs](https://github.com/redox-rpi/rpi-open-firmware/blob/redox-rpi/docs/README.md)
- Which models we support and how far each one gets: [models](https://github.com/redox-rpi/rpi-open-firmware/blob/redox-rpi/docs/models.md)
