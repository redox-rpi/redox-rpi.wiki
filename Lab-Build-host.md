# Lab: build host

One x86_64 Linux machine on the lab LAN does everything server-side. In these pages it is simply called the build host.

## What it does

- **Builds** redox-rpi images (`scripts/build-image.sh`). Builds take a lock (`scripts/with-build-lock.sh`) so two builds never run at once.
- **Serves** network boot files over TFTP and HTTP ([Network boot](Lab-Netboot)), plus SD card images for people to write.
- **Records** the serial consoles of all boards ([Serial consoles](Lab-Serial-consoles)).
- **Switches** the Pi 3B+'s power through the [smart plug](Lab-Power-switching).
- **Runs** the [QEMU runner](Lab-QEMU) and the nightly job that builds main, tests it on the Pi 3B+ and keeps the stable image.

## Clones

The build host keeps several clones of redox-rpi:
- a shared one, whose branch is never switched;
- one used only by the nightly job;
- one per topic, where agents build and work.

## Agents

The project's AI agents run as sessions on the build host. Each has its own clone and branch. The Pi test agent alone uses the boards, through a queue of test rows in pi-tests.
