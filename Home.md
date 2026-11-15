# Redox on Raspberry Pi Wiki

[Redox OS](https://www.redox-os.org/) is a microkernel operating system written in Rust. The **redox-rpi** project brings it to the Raspberry Pi: an unofficial fork, built by one maintainer and a team of AI coding agents, open to everyone who wants to help. This wiki explains what the project covers, how it is built up, and what we know about the hardware.

## Scope

| Board | State |
|---|---|
| Raspberry Pi 3B+ | main test board, every release is tested on it |
| Raspberry Pi Zero 2 W | runs the same image; network through a USB Ethernet HAT |
| Raspberry Pi 3B, 3A+ | same chip family, expected to work, not tested |
| Raspberry Pi 4, 400, CM4 | next board family, bring-up has started on the Pi 400 |
| Raspberry Pi 5, 500, CM5 | after the Pi 4 |
| Pi 1, 2, Zero, Zero W, Pico | out of scope: Redox needs a 64-bit CPU with an MMU |

## What works on the Pi 3B+

![Raspberry Pi 3B+ board: green parts work in Redox, amber parts are in progress, gray parts are not supported yet](images/pi3b-plus-support.svg)

| Part on the board | State | Driver or project |
|---|---|---|
| 4× Cortex-A53, clock scaling | works | kernel patches, `rpi-firmwared` ([firmware](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/firmware.md)) |
| microSD card | works | `sdhost` ([sdcard](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/sdcard.md)) |
| USB ports, hub, keyboard, mouse, storage | works | `dwc2d` ([usb](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/usb.md)) |
| Gigabit Ethernet | works | LAN7800 driver ([network](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/network.md)) |
| HDMI picture | works | `rpi-fbd`; own display driver [vc4d](https://github.com/redox-rpi/vc4d) in progress ([graphics](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/graphics.md)) |
| HDMI sound | in progress | [#423](https://github.com/redox-rpi/redox-rpi/issues/423) |
| Headphone jack, sound | works | PWM audio, `audiod` ([audio](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/audio.md)) |
| GPIO, I2C, SPI on the pin header | first versions | ([gpio](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/gpio.md)) |
| Serial console (UART) | works | ([boot](https://github.com/redox-rpi/redox-rpi/blob/main/docs/topics/boot.md)) |
| Switching off (power chip) | not yet | [#418](https://github.com/redox-rpi/redox-rpi/issues/418) |
| Wi-Fi, Bluetooth | not yet | Wi-Fi planned for v0.6.0 |
| Camera (CSI), display (DSI), 3D, PoE | not yet | no plans yet |

The hardware facts behind this are in [Hardware](Hardware).

## How the project is built up

The parts follow the project's product breakdown (PBS); the numbers are used in issues.

| | Part | Where |
|---|---|---|
| 1 | **Boards**: see Scope above | [Hardware](Hardware) |
| 2.1 | **Boot chain**: Pi firmware or our own open firmware, U-Boot with a boot menu (SD card or network), Redox bootloader | [rpi-open-firmware](https://github.com/redox-rpi/rpi-open-firmware) and its [wiki](https://github.com/redox-rpi/rpi-open-firmware/wiki) |
| 2.2 | **Kernel**: the Redox microkernel with small patches for the Pi | [redox-rpi](https://github.com/redox-rpi/redox-rpi) `patches/kernel/` |
| 2.3 | **Drivers**: each one a normal program (USB, SD card, Ethernet, display, sound, GPIO, clock) | [redox-rpi](https://github.com/redox-rpi/redox-rpi), [vc4d](https://github.com/redox-rpi/vc4d) |
| 2.4 | **System**: C library, network stack, file system, time, sound server, package manager | [relibc](https://github.com/redox-rpi/relibc), [redox-rpi](https://github.com/redox-rpi/redox-rpi) |
| 2.5 | **Programs**: shell and tools, optional desktop, a C compiler on the Pi | [tinycc](https://github.com/redox-rpi/tinycc) |
| 3 | **Build and test**: reproducible builds, CI, a test lab with real Pis | [redox-rpi](https://github.com/redox-rpi/redox-rpi), [pi-tests](https://github.com/redox-rpi/pi-tests), [vc4-toolchain](https://github.com/redox-rpi/vc4-toolchain) |
| 4 | **Releases**: an SD card image every week | [releases](https://github.com/redox-rpi/redox-rpi/releases) |

Side projects around the Pi's graphics chip: [VideoCore IV](VideoCore-IV).

## Where we need help

Our lab has a Pi 3B+, a Zero 2 W, a Pi 400 and a CM5 board. Help is most welcome where we cannot test ourselves:

- **Boards we don't have:** Pi 3B and 3A+, Pi 4B and CM4, Pi 5 and 500. Booting a release and reporting what happens already helps.
- **Hardware on the board we don't use yet:** camera modules (CSI), DSI displays, HATs, PoE.
- **USB devices:** sound cards, gamepads, network adapters, card readers; tell us which ones work.
- **Wi-Fi:** testers and know-how for the CYW43455 chip.
- **No hardware at all:** issues labelled [needs:nothing](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen+label%3Aneeds%3Anothing) or [needs:qemu](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen+label%3Aneeds%3Aqemu).

How to start: [join the project](https://github.com/redox-rpi/redox-rpi/blob/main/docs/join.md). Questions: [Discussions](https://github.com/redox-rpi/redox-rpi/discussions) or Matrix [#redox-rpi:matrix.org](https://matrix.to/#/#redox-rpi:matrix.org).

## About this wiki

The wiki holds reading material that several repositories share: the project overview and the hardware. Plans and tasks live in the [issues](https://github.com/redox-rpi/redox-rpi/issues); docs that change with the code stay in each repository's `docs/`. Hardware facts come from public documents, the Linux devicetree and our own measurements ([pi-tests](https://github.com/redox-rpi/pi-tests)).
