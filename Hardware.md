# Hardware

The boards Redox runs on, or will run on, and what works on them. Below the overview are the details we collected for developers: chips, address maps, boot, clocks, power and peripherals. The software we build for these boards is described on [Home](Home).

## Boards

| Board | Chip | State | Details |
|---|---|---|---|
| Raspberry Pi 3B+ | BCM2837B0 | main test board, every release is tested on it | [Pi 3B+](Pi-3B-plus) |
| Raspberry Pi Zero 2 W | RP3A0 (BCM2710A1) | runs the same image; network through a USB Ethernet HAT | [Pi 3B+](Pi-3B-plus) |
| Raspberry Pi 3B | BCM2837 | runs the same image; its Ethernet chip (LAN9514) needs its own driver, in progress ([#981](https://github.com/redox-rpi/redox-rpi/issues/981)) | [Pi 3B](#the-pi-3b) |
| Raspberry Pi 3A+ | BCM2837B0 | same chip as the 3B+, expected to work, not tested | |
| Raspberry Pi 4, 400, CM4 | BCM2711 | next board family, bring-up has started on the Pi 400 | [Pi 400](Pi-400) |
| Raspberry Pi 5, 500, CM5 | BCM2712 + RP1 | after the Pi 4 | [Pi 5 and CM5](Pi-5) |
| Pi 1, 2, Zero, Zero W, Pico | | out of scope: Redox needs a 64-bit CPU with an MMU | |

## What works on the Pi 3B+

![Raspberry Pi 3B+ board: green parts work in Redox, light green works in part, amber parts are in progress, gray parts are not supported yet](images/pi3b-plus-support.svg)

| Part on the board | State | Driver or project | Open issues |
|---|---|---|---|
| 4× Cortex-A53, clock scaling | works | kernel patches, `rpi-firmwared` ([firmware](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/firmware.md)) | [![features](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Afirmware%22%20-label%3Abug&label=features&color=blue&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Afirmware%22%20-label%3Abug) [![bugs](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Afirmware%22%20label%3Abug&label=bugs&color=red&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Afirmware%22%20label%3Abug) |
| microSD card | works | `bcm2835-sdhostd` ([sdcard](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/sdcard.md)) | [![features](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Asdcard%22%20-label%3Abug&label=features&color=blue&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Asdcard%22%20-label%3Abug) [![bugs](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Asdcard%22%20label%3Abug&label=bugs&color=red&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Asdcard%22%20label%3Abug) |
| USB ports, hub, keyboard, mouse, storage | works | `dwc2d` ([usb](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/usb.md)) | [![features](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Ausb%22%20-label%3Abug&label=features&color=blue&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Ausb%22%20-label%3Abug) [![bugs](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Ausb%22%20label%3Abug&label=bugs&color=red&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Ausb%22%20label%3Abug) |
| Gigabit Ethernet | works | LAN7800 driver in `dwc2d` ([network](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/network.md)) | [![features](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Anetwork%22%20-label%3Abug&label=features&color=blue&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Anetwork%22%20-label%3Abug) [![bugs](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Anetwork%22%20label%3Abug&label=bugs&color=red&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Anetwork%22%20label%3Abug) |
| HDMI picture | works | `rpi-fbd`; own display driver [vc4d](https://github.com/redox-rpi/vc4d) in progress ([graphics](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/graphics.md)) | [![features](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Agraphics%22%20-label%3Abug&label=features&color=blue&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Agraphics%22%20-label%3Abug) [![bugs](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Agraphics%22%20label%3Abug&label=bugs&color=red&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Agraphics%22%20label%3Abug) |
| Sound: headphone jack and HDMI | works | one driver for both outputs, `bcm2835-audiohwd`, with `audiod`; switch with `audio-output jack` or `hdmi` ([audio](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/audio.md)) | [![features](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Aaudio%22%20-label%3Abug&label=features&color=blue&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Aaudio%22%20-label%3Abug) [![bugs](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Aaudio%22%20label%3Abug&label=bugs&color=red&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Aaudio%22%20label%3Abug) |
| GPIO, I2C, SPI on the pin header | works | `bcm2835-gpiod`, `-i2cd`, `-spid`, in every image ([gpio](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/gpio.md)) | [![features](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Agpio%22%20-label%3Abug&label=features&color=blue&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Agpio%22%20-label%3Abug) [![bugs](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Agpio%22%20label%3Abug&label=bugs&color=red&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Agpio%22%20label%3Abug) |
| Serial console (UART) | works | ([boot](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/boot.md)) | [![features](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Aboot%22%20-label%3Abug&label=features&color=blue&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Aboot%22%20-label%3Abug) [![bugs](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Aboot%22%20label%3Abug&label=bugs&color=red&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Aboot%22%20label%3Abug) |
| Switching off | works | `kstop` halts the board through the watchdog, as Linux does; the power chip itself is not driven ([firmware](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/firmware.md)) | [![features](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Afirmware%22%20-label%3Abug&label=features&color=blue&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Afirmware%22%20-label%3Abug) [![bugs](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Afirmware%22%20label%3Abug&label=bugs&color=red&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Afirmware%22%20label%3Abug) |
| Wi-Fi | works | `bcm2835-sdiod` over SDIO, WPA2-PSK through the chip's own supplicant; set up with `wifi-set` or `net-setup`, switched in `/etc/net/config.toml` ([network](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/network.md), [#26](https://github.com/redox-rpi/redox-rpi/issues/26)) | [![features](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Anetwork%22%20-label%3Abug&label=features&color=blue&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Anetwork%22%20-label%3Abug) [![bugs](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Anetwork%22%20label%3Abug&label=bugs&color=red&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Anetwork%22%20label%3Abug) |
| Bluetooth | in progress | tool `bt`: firmware upload, LE scan ([firmware](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/firmware.md#bluetooth), [#54](https://github.com/redox-rpi/redox-rpi/issues/54)) | [![features](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Afirmware%22%20-label%3Abug&label=features&color=blue&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Afirmware%22%20-label%3Abug) [![bugs](https://img.shields.io/github/issues-search/redox-rpi/redox-rpi?query=is%3Aopen%20label%3A%22topic%3Afirmware%22%20label%3Abug&label=bugs&color=red&style=flat-square)](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen%20label%3A%22topic%3Afirmware%22%20label%3Abug) |
| Power over Ethernet (PoE HAT) | works | needs no OS support: the HAT powers the board; tested on a Zero 2 W with a PoE hub. The fan on the official PoE HAT is switched through the firmware and has no driver yet |  |
| 3D (V3D) | in progress | `v3dd` and Mesa on the Pi 4 and 400 first; 3D on the 3B+'s VideoCore IV is planned ([graphics](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/graphics.md)) | |
| Camera (CSI), display (DSI) | not yet | no plans yet |  |

The Zero 2 W has the same parts except Ethernet, the USB hub and the headphone jack.

## The Pi 3B

The Pi 3 Model B is the 3B+'s predecessor with the older chip revision. Same CPU cores, SD card, USB controller, HDMI, sound and pin header as in the table above, so the same image and drivers apply. It differs in:

| Part | Pi 3B | Pi 3B+ | In Redox |
|---|---|---|---|
| Chip, CPU clock | BCM2837, up to 1.2 GHz | BCM2837B0, up to 1.4 GHz | same kernel and `rpi-firmwared` |
| USB hub and Ethernet | SMSC LAN9514: 4 USB ports and 10/100 Ethernet in one chip (USB ID 0424:ec00) | Microchip LAN7515: hub plus gigabit LAN7800 | LAN9514 driver `smsc95xx` in `dwc2d`, in progress ([#981](https://github.com/redox-rpi/redox-rpi/issues/981)); until then a USB Ethernet adapter (LAN7800 or RTL8152/8153) works |
| Wi-Fi, Bluetooth | CYW43438, 2.4 GHz only | CYW43455, 2.4 and 5 GHz | the `wifi` experiment is written for the 3B+ and Zero 2 W chips |
| PoE header | none | yes | – |

## Inside the chip

- [VideoCore IV](VideoCore-IV): the VPU that boots the Pi and the GPU with the display, and our projects for both
- [VideoCore IV display](VideoCore-IV-display): HVS, pixel valves, HDMI and EDID, what the firmware sets up and what vc4d takes over

## Firmware

- Broadcom's firmware files, one page each, by platform: [Broadcom](https://github.com/redox-rpi/rpi-open-firmware/wiki/Broadcom) (rpi-open-firmware wiki)
- Our own open firmware: [rpi-open-firmware wiki](https://github.com/redox-rpi/rpi-open-firmware/wiki)

## Sources

The facts come from public documents, the Linux devicetree and our own measurements on the lab's boards (rows in [pi-tests](https://github.com/redox-rpi/pi-tests)).
