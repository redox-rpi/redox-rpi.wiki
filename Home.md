# Redox on Raspberry Pi Wiki

[Redox OS](https://www.redox-os.org/) is a microkernel operating system written in Rust. The **redox-rpi** project brings it to the Raspberry Pi: an unofficial fork, built by one maintainer and a team of AI coding agents, open to everyone who wants to help. This wiki explains the software we build, how the project is organised, and what we know about the hardware.

## Scope: the software on the Pi

Our product is the software that runs on the Pi; the boards are described on [Hardware](Hardware). Most of it is Redox OS itself, built from pinned upstream revisions ([`config/upstream.lock`](https://github.com/redox-rpi/redox-rpi/tree/main/config/upstream.lock)) with patches on top ([`patches/`](https://github.com/redox-rpi/redox-rpi/tree/main/patches)). Some parts are our own, and a few are forks in their own repositories.

**Legend:** ⬜ upstream Redox, unchanged · 🟨 upstream with our patches · 🟩 our own

### From switch-on to the shell

| Layer | Part | Origin | Notes |
|---|---|---|---|
| Boot | Pi firmware (`bootcode.bin`, `start.elf`) | Broadcom, closed | default today; see the firmware story below |
| Boot | [rpi-open-firmware](https://github.com/redox-rpi/rpi-open-firmware) | 🟩 our fork, open | boots the 3B+ without Broadcom code, experimental |
| Boot | U-Boot with a boot menu (SD card or network) | 🟨 U-Boot + our config | [`config/bootmenu.cmd`](https://github.com/redox-rpi/redox-rpi/tree/main/config/bootmenu.cmd) |
| Boot | Redox bootloader | 🟨 3 patches | |
| Kernel | Redox microkernel | 🟨 15 patches | second CPUs, BCM2835 interrupts to user space, reset, caches, scheduler and signal fixes |
| Kernel | devicetree parser `fdt` | 🟨 1 patch | |
| Drivers | everything in user space, one program per device | 🟨 `base`, 55 patches | our drivers are listed below |
| System | C library [relibc](https://github.com/redox-rpi/relibc) | 🟨 15 patches, own fork | |
| System | network stack, DHCP | 🟨 in `base` | several adapters, multicast, TCP and IPv4 fixes |
| System | file system RedoxFS | 🟨 5 patches | |
| System | init, getty, input, sound server `audiod` | 🟨 / ⬜ in `base` | |
| Programs | Ion shell, coreutils, package manager `pkg` | ⬜ | |
| Programs | Orbital desktop, optional (beta) | ⬜ | `sudo desktop` starts it |
| Programs | our tools (below) | 🟩 | |

### Drivers we wrote

| Driver | Device | Topic |
|---|---|---|
| `dwc2d` | USB host: hubs, keyboard, mouse, storage, hotplug; Ethernet LAN7800 (3B+), RTL8152/8153 and CDC (Zero HATs) | [usb](https://github.com/redox-rpi/redox-rpi/tree/main/docs/topics/usb.md), [network](https://github.com/redox-rpi/redox-rpi/tree/main/docs/topics/network.md) |
| `bcm2835-sdhostd` | SD card (the upstream `bcm2835-sdhcid` got fixes) | [sdcard](https://github.com/redox-rpi/redox-rpi/tree/main/docs/topics/sdcard.md) |
| `rpi-firmwared` | firmware mailbox: clocks, CPU governor, temperature, power LED | [firmware](https://github.com/redox-rpi/redox-rpi/tree/main/docs/topics/firmware.md) |
| `rpi-fbd` | HDMI picture through the firmware | [graphics](https://github.com/redox-rpi/redox-rpi/tree/main/docs/topics/graphics.md) |
| [vc4d](https://github.com/redox-rpi/vc4d) | own display driver for the VC4 (HVS, planes, cursor), in progress | [graphics](https://github.com/redox-rpi/redox-rpi/tree/main/docs/topics/graphics.md) |
| `bcm2835-pwmaudiod` | sound on the headphone jack | [audio](https://github.com/redox-rpi/redox-rpi/tree/main/docs/topics/audio.md) |
| `bcm2835-hdmiaudiod` | sound over HDMI, in progress ([#423](https://github.com/redox-rpi/redox-rpi/issues/423)) | [audio](https://github.com/redox-rpi/redox-rpi/tree/main/docs/topics/audio.md) |
| `bcm2835-gpiod`, `-i2cd`, `-spid` | pin header: GPIO, I2C, SPI | [gpio](https://github.com/redox-rpi/redox-rpi/tree/main/docs/topics/gpio.md) |

Which part of the board each driver serves: [What works on the Pi 3B+](Hardware#what-works-on-the-pi-3b).

### The firmware story

A Raspberry Pi does not start on its ARM cores. The graphics chip, the VideoCore IV, starts first and runs Broadcom's closed firmware from the SD card; only then does it wake the ARM cores and hand over to U-Boot and Redox. So every Pi OS, Redox included, depends on a closed binary at its very first step.

[rpi-open-firmware](https://github.com/redox-rpi/rpi-open-firmware) replaces it. It is our fork of an older community project, brought up again for the Pi 3B+: it starts the chip, sets up memory and clocks, reads the SD card and boots, with no Broadcom code. It is built with GCC or with our own compiler for the VideoCore ([tinycc](https://github.com/redox-rpi/tinycc) with a VC4 backend), tested in a simulator and with the [vc4-toolchain](https://github.com/redox-rpi/vc4-toolchain). Details: [VideoCore IV](VideoCore-IV) and the [rpi-open-firmware wiki](https://github.com/redox-rpi/rpi-open-firmware/wiki).

### More software on the Pi

- **A C compiler on the Pi:** [tinycc](https://github.com/redox-rpi/tinycc) builds C programs on the Pi itself.
- **Our tools** ([`tools/`](https://github.com/redox-rpi/redox-rpi/tree/main/tools)): `welcome` (first steps on the console), `volume` and `tone` (sound), `i2c` and `spi` (pin header), `timesync` and `zoneinfo` (correct time from the internet), `cputop`, `socdump`, `reboot`, `pkg-persist` (packages that survive a reboot), `devshd` (development shell for the lab, not in releases) and more.
- **Packages** from the Redox package server through `pkg`.

## How the project is built up

The parts follow the project's product breakdown (PBS); the numbers are used in issues.

| | Part | Where |
|---|---|---|
| 1 | **Boards**: which ones and what works on them | [Hardware](Hardware) |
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
- **Hardware on the board we don't use yet:** camera modules (CSI), DSI displays, HATs.
- **USB devices:** sound cards, gamepads, network adapters, card readers; tell us which ones work.
- **Wi-Fi:** testers and know-how for the CYW43455 chip.
- **No hardware at all:** issues labelled [needs:nothing](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen+label%3Aneeds%3Anothing) or [needs:qemu](https://github.com/redox-rpi/redox-rpi/issues?q=is%3Aopen+label%3Aneeds%3Aqemu).

How to start: [join the project](https://github.com/redox-rpi/redox-rpi/blob/main/docs/join.md). Questions: [Discussions](https://github.com/redox-rpi/redox-rpi/discussions) or Matrix [#redox-rpi:matrix.org](https://matrix.to/#/#redox-rpi:matrix.org).

## About this wiki

The wiki holds reading material that several repositories share: the project overview and the hardware. Plans and tasks live in the [issues](https://github.com/redox-rpi/redox-rpi/issues); docs that change with the code stay in each repository's `docs/`. Hardware facts come from public documents, the Linux devicetree and our own measurements ([pi-tests](https://github.com/redox-rpi/pi-tests)).
