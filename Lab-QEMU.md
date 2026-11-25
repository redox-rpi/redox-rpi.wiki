# Lab: QEMU runner

Tests that do not need real hardware run in QEMU on the [build host](Lab-Build-host). QEMU's `raspi3b` machine emulates a Raspberry Pi 3: four cores, the interrupt controller and the SD card controller. It has no Ethernet, USB or display hardware of the Pi. See [testing.md](https://github.com/redox-rpi/redox-rpi/blob/main/docs/testing.md).

| Script | Use |
|---|---|
| `scripts/qemu-raspi3b.sh` | boot a kernel or an image interactively (Linux and macOS, also over SSH) |
| `scripts/qemu-run.sh` | boot the network boot image, run commands as root through devshd, print their output, stop QEMU; the serial log stays in `images/qrun.log` |

- The test agents use QEMU for a dry run before a row goes to a real board, and for the regression set.
- Faults that depend on real hardware still need a board: USB, network chips, display, the timing of the real CPU.
