# Test environment

The lab where redox-rpi images are tested on real hardware. All devices sit on a private lab LAN. Nothing in the lab is reachable from the internet.

Test rows, reports and results live in the [pi-tests](https://github.com/redox-rpi/pi-tests) repository. These pages describe the setup itself.

## Devices

- [Pi 3B+](Lab-Pi-3B-plus): the main test board, network boot, fully automated.
- [Pi 400](Lab-Pi-400): the Pi 4 family board (BCM2711), network boot, automated and with a person.
- [Zero 2 W](Lab-Zero-2-W): the second Pi 3 family board, boots from an SD card.
- [CM5 IO Board](Lab-CM5-IO-Board): a Compute Module 5 board in the lab, not wired into the test setup.

## Infrastructure

- [Build host](Lab-Build-host): builds the images and runs the lab services.
- [Network boot (TFTP)](Lab-Netboot): how the boards load Redox from the build host.
- [Serial consoles](Lab-Serial-consoles): USB serial adapters and the console logs.
- [Power switching](Lab-Power-switching): the smart plug that power-cycles the Pi 3B+.
- [HDMI capture (KVM)](Lab-HDMI-capture): screen, keyboard and mouse of a board in a browser.
- [QEMU runner](Lab-QEMU): emulated Pi 3 for tests without hardware.

## How a test runs

1. A test row in pi-tests names an image, the board and the steps.
2. The Pi test agent stages the image on the build host's TFTP server.
3. It resets the board (serial console, devsh or the smart plug), and the board network-boots the image.
4. Checks run over `devsh` (a test-only remote shell on port 2323) and the serial console. A person helps only when a step needs hands, such as moving a card or a cable.
5. Afterwards the stable image is staged again.
