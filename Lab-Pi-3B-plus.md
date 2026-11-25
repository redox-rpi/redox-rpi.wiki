# Lab: Pi 3B+

The main test board. Most automated tests run here. See [Pi 3B+ and Zero 2 W](Pi-3B-plus) for the board itself.

| Part | Setup |
|---|---|
| Board | Raspberry Pi 3 Model B+, 1 GiB |
| Boot | [network boot](Lab-Netboot) from the build host. A small boot selector card in the slot holds the firmware; a serial monitor in place of `bootcode.bin` waits 5 s for Enter, then chains the Broadcom boot code. |
| Network | built-in LAN7800 Ethernet on the lab LAN |
| Console | [serial adapter](Lab-Serial-consoles) on the GPIO UART, logged on the build host |
| Power | through the [smart plug](Lab-Power-switching), so it can be power-cycled from the build host |
| Screen | HDMI to the [KVM](Lab-HDMI-capture) |
| Remote shell | `devsh` on port 2323 in test images |

## Images

- **Stable image:** the newest main build that passed the standard checks. It is staged whenever no test runs. A nightly job on the build host builds main, tests it on this board, and keeps it as the stable image if it passes.
- **Test images:** staged for one test, then replaced by the stable image again.
- **SD card images:** for tests that need a card, a person writes the card with SwiftFlash from the lab's image server.

## Resets

In order of preference:
1. `reboot` over devsh.
2. A reset typed on the serial console.
3. A power cycle with the smart plug.
