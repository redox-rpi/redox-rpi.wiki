# Hardware

The boards Redox runs on, or will run on, and what works on them. Below the overview are the details we collected for developers: chips, address maps, boot, clocks, power and peripherals. The software we build for these boards is described on [Home](Home).

## Boards

| Board | Chip | State | Details |
|---|---|---|---|
| Raspberry Pi 3B+ | BCM2837B0 | main test board, every release is tested on it | [Pi 3B+](Pi-3B-plus) |
| Raspberry Pi Zero 2 W | RP3A0 (BCM2710A1) | runs the same image; network through a USB Ethernet HAT | [Pi 3B+](Pi-3B-plus) |
| Raspberry Pi 3B, 3A+ | BCM2837 / BCM2837B0 | same chip family, expected to work, not tested | |
| Raspberry Pi 4, 400, CM4 | BCM2711 | next board family, bring-up has started on the Pi 400 | [Pi 400](Pi-400) |
| Raspberry Pi 5, 500, CM5 | BCM2712 + RP1 | after the Pi 4 | [Pi 5 and CM5](Pi-5) |
| Pi 1, 2, Zero, Zero W, Pico | | out of scope: Redox needs a 64-bit CPU with an MMU | |

## What works on the Pi 3B+

![Raspberry Pi 3B+ board: green parts work in Redox, amber parts are in progress, gray parts are not supported yet](images/pi3b-plus-support.svg)

| Part on the board | State | Driver or project |
|---|---|---|
| 4× Cortex-A53, clock scaling | works | kernel patches, `rpi-firmwared` ([firmware](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/firmware.md)) |
| microSD card | works | `bcm2835-sdhostd` ([sdcard](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/sdcard.md)) |
| USB ports, hub, keyboard, mouse, storage | works | `dwc2d` ([usb](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/usb.md)) |
| Gigabit Ethernet | works | LAN7800 driver in `dwc2d` ([network](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/network.md)) |
| HDMI picture | works | `rpi-fbd`; own display driver [vc4d](https://github.com/redox-rpi/vc4d) in progress ([graphics](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/graphics.md)) |
| HDMI sound | in progress | `bcm2835-hdmiaudiod`, [#423](https://github.com/redox-rpi/redox-rpi/issues/423) |
| Headphone jack, sound | works | `bcm2835-pwmaudiod`, `audiod` ([audio](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/audio.md)) |
| GPIO, I2C, SPI on the pin header | first versions | `bcm2835-gpiod`, `-i2cd`, `-spid` ([gpio](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/gpio.md)) |
| Serial console (UART) | works | ([boot](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/boot.md)) |
| Switching off (power chip) | not yet | [#418](https://github.com/redox-rpi/redox-rpi/issues/418) |
| Wi-Fi | not yet | feature [#26](https://github.com/redox-rpi/redox-rpi/issues/26) |
| Bluetooth | in progress | feature [#54](https://github.com/redox-rpi/redox-rpi/issues/54) |
| Power over Ethernet (PoE HAT) | works | needs no OS support: the HAT powers the board; tested on a Zero 2 W with a PoE hub. The fan on the official PoE HAT is switched through the firmware and has no driver yet |
| Camera (CSI), display (DSI), 3D | not yet | no plans yet |

The Zero 2 W has the same parts except Ethernet, the USB hub and the headphone jack.

## Inside the chip

- [VideoCore IV](VideoCore-IV): the VPU that boots the Pi and the GPU with the display, and our projects for both

## Firmware

- Broadcom's closed firmware files, one page each: [Broadcom](https://github.com/redox-rpi/rpi-open-firmware/wiki/Broadcom) (rpi-open-firmware wiki)
- Our own open firmware and which models it reaches: [rpi-open-firmware wiki](https://github.com/redox-rpi/rpi-open-firmware/wiki), [models](https://github.com/redox-rpi/rpi-open-firmware/wiki/Models)

## Sources

The facts come from public documents, the Linux devicetree and our own measurements on the lab's boards (rows in [pi-tests](https://github.com/redox-rpi/pi-tests)).
