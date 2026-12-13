# Make a Redox boot SD card

This page shows how the release card (for example
`redox-rpi-v0.9.0-pi3bplus.img.xz`) is made, and how you build the same
card yourself. To put your own program on the card, see
[Develop Rust software for redox-rpi](Develop-Rust-software).

The card works in a **Raspberry Pi 3 Model B+** and a **Raspberry Pi
Zero 2 W**, and in the Pi 3 Model B (without "+"), where `dwc2d` drives
its LAN9514 Ethernet as a beta
([#981](https://github.com/redox-rpi/redox-rpi/issues/981)).

## The quick way: the release card

Download `redox-rpi-v0.9.0-pi3bplus.img.xz` from the
[releases](https://github.com/redox-rpi/redox-rpi/releases) and write it
with Raspberry Pi Imager ("Choose OS" → "Use custom"). Imager reads the
`.xz` file directly. Skip its offer to change settings: they are for
Raspberry Pi OS. The
[getting started guide](https://github.com/redox-rpi/redox-rpi/blob/main/docs/getting-started.md)
explains the rest.

## How the card is made

The Redox book ([aarch64](https://doc.redox-os.org/book/aarch64.html))
builds U-Boot, writes Redox's `harddrive.img` to the card and then copies
the Raspberry Pi firmware and U-Boot onto it by hand. This project does
it differently: the Pi firmware starts Redox directly, without U-Boot and
without the Redox bootloader, and a script makes the whole card.

It takes two steps:

1. `scripts/build-image.sh` builds Redox (kernel, drivers, programs) into
   a disk image, `harddrive.img`. That image is **not yet a card for the
   Pi**: it has no Raspberry Pi firmware on it.
2. `scripts/make-sdcard.sh --direct` turns it into the card. It downloads
   the Raspberry Pi firmware, puts the Redox kernel into `kernel8.img`
   and writes the partitions.

The finished card has three partitions:

| Partition | Content |
|---|---|
| 1, FAT, 63 MiB | Raspberry Pi firmware (`bootcode.bin`, `start.elf`, `fixup.dat`, device trees, overlays), `config.txt`, `cmdline.txt`, `kernel8.img`, `initramfs` |
| 2, RedoxFS, about 230 MiB | the Redox root filesystem |
| 3, RedoxFS, 64 MiB | the data partition (`/scheme/data`); on the first boot it grows to the end of the card |

Redox counts partitions from 0, so its messages call partition 3
`/scheme/disk.mmc/0p2`.

The Pi firmware reads `config.txt`, loads `kernel8.img` and the
`initramfs`, and starts them. `kernel8.img` is a small stub
([tools/rpi-boot-stub](https://github.com/redox-rpi/redox-rpi/tree/main/tools/rpi-boot-stub))
with the Redox kernel inside. The `initramfs` holds Redox's initfs, which
has the SD card driver. It mounts partition 2, whose UUID is in
`cmdline.txt`, as the root filesystem.

### Where the firmware comes from

There is no clone of
[raspberrypi/firmware](https://github.com/raspberrypi/firmware).
`scripts/rpi-firmware.sh` downloads only the files the card needs, from a
fixed release tag of that repository (`FIRMWARE_TAG`, `1.20260915` in
v0.9.0), and keeps them in `build/firmware/<tag>/`. These files are
Broadcom's closed firmware, under their `LICENCE.broadcom`, which goes
onto the card with them.

## Build the card yourself

### 1. What you need

- **An x86_64 Linux machine**, or a VM on x86_64 hardware. Debian,
  Ubuntu, Fedora and Arch work. macOS and ARM machines cannot do the
  full build.
- **About 20 GB of free disk space.**
- **Time:** the first build took 7 minutes on a 12-core machine that
  already had Rust and the crates. On a new machine the downloads come on
  top.
- **A microSD card** of at least 2 GB. Everything on it is erased.

### 2. Set up the machine

Redox's setup script installs the packages and Rust that the build
needs. `-d` installs only the dependencies:

```bash
curl -sf https://gitlab.redox-os.org/redox-os/redox/raw/master/native_bootstrap.sh -o native_bootstrap.sh
```

```bash
bash -e native_bootstrap.sh -d
```

```bash
source ~/.cargo/env
```

Do the `source` line in every new terminal (or log out and in again).

The card step needs a few more tools: a Rust target for the boot stub,
`aarch64-linux-gnu-objcopy`, `sfdisk`, `partx`, `mtools` and `xz`. On
Debian and Ubuntu:

```bash
rustup target add aarch64-unknown-none
```

```bash
sudo apt install binutils-aarch64-linux-gnu fdisk util-linux mtools xz-utils
```

On Fedora or Arch the package names differ; the commands above are what
you need.

### 3. Get the sources

```bash
git clone https://github.com/redox-rpi/redox-rpi.git ~/redox-rpi
```

```bash
cd ~/redox-rpi
```

```bash
git switch -c my-card v0.9.0
```

`my-card` is a branch that starts at the release v0.9.0. The Redox
sources (kernel, drivers, programs) are not in this folder yet: the build
script downloads them on the first build, at the versions in
`config/upstream.lock`, and applies this project's patches.

### 4. Build Redox

```bash
scripts/build-image.sh --release-netboot
```

`--release-netboot` is the variant the release card is made from: the
packages of the SD card image, without the developer tools. (The name
comes from the lab, where the same image is also booted over the
network.) The build refuses to start when files in `patches/`, `config/`,
`scripts/` or `tools/` have uncommitted changes, so every card can be
traced back to an exact state of the sources.

At the end it prints the build ID and the manifest, for example (here with one commit of your own on the branch)

```
build v0.9.0-1-g14b73d79+x6849, manifest /home/you/redox-rpi/build/manifests/release-netboot-v0.9.0-1-g14b73d79+x6849.toml
```

that is: v0.9.0, one commit on top, at commit `14b73d79`, plus the
experiments with the hash `x6849`. The manifest lists every package,
patch and experiment in the image. A build without `--release` also gets
a few test tools (`config/test-experiments.conf`); the login screen lists
them.

The image is `upstream/redox/build/aarch64/release-netboot/harddrive.img`.

### 5. Make the card

```bash
scripts/make-sdcard.sh --direct upstream/redox/build/aarch64/release-netboot/harddrive.img --card-root --out build/my-card.img
```

- `--direct`: the Pi firmware starts Redox, no U-Boot.
- `--card-root`: the root filesystem is on the card (partition 2), not
  in RAM, so changes survive a reboot.

It takes about 20 seconds and writes `build/my-card.img` (about 370 MB)
and `build/my-card.img.xz` (about 30 MB). It prints the partition table
at the end.

The release card is made the same way, with `--release <name>` added to
step 4 so the card shows the release name.

### 6. Write the card and boot

**Raspberry Pi Imager:** "Choose OS" → "Use custom" → pick
`my-card.img.xz` → choose the card → write.

**Or on Linux with `dd`**, if you know which device is the card. Writing
to the wrong device erases that disk:

```bash
sudo dd if=build/my-card.img of=/dev/sdX bs=4M conv=fsync
```

Card into the Pi, then HDMI and a USB keyboard (or a serial adapter),
Ethernet, and power. Above the login prompt the Pi shows the build ID.
Log in as `root` with the password `password`, or as `user` with no
password. To switch off, run `poweroff`.

## Common errors

| What you see | What to do |
|---|---|
| The screen stays black and nothing happens | The card has no Pi firmware. You wrote `harddrive.img` from step 4: write `my-card.img` from step 5. |
| `cargo: command not found` | `source ~/.cargo/env` in this terminal. |
| `aarch64-linux-gnu-objcopy: command not found` | Install `binutils-aarch64-linux-gnu` (step 2). |
| `can't find crate for core` ... `aarch64-unknown-none` | `rustup target add aarch64-unknown-none` (step 2). |
| `uncommitted changes` and the build stops | Commit your changes, or run `git status` to see them. |
| `another build is running in ..., waiting for it` | Only one build runs per folder. It goes on by itself. |

Something else? Open an [issue](https://github.com/redox-rpi/redox-rpi/issues)
with the build ID, the command and the last lines of its output. This is
an unofficial fork: please report problems here, not to Redox.
