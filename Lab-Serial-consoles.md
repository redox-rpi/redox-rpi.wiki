# Lab: serial consoles

Each board's UART goes to a USB serial adapter on the [build host](Lab-Build-host), at 115200 baud.

## Setup

- One adapter per board: Pi 3B+, Pi 400, Zero 2 W.
- The adapters are addressed by their fixed `/dev/serial/by-path/` names, never by `ttyUSBn`, because those numbers can change when the host restarts.
- One systemd user service per board reads its adapter and writes everything to a log file. The services restart by themselves.
- A timer rotates the logs every night and keeps 14 days.

## Rules

- **Read the log, never the device.** A second reader on the adapter takes bytes away from the log.
- **Type slowly and only at the prompt.** Send one character every 0.15 s, and only after `redox login:` of the current boot. Earlier keys go to the bootloader.
- The test scripts add a host timestamp to each serial line, so boot times can be measured.
