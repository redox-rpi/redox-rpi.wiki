# Build your own SD card with your own Rust program

This guide takes you from an empty Linux machine to a Raspberry Pi that
runs Redox with a Rust program you wrote. It starts from the release
v0.8.0, so you build the same system as the release card, plus your
program.

You should know Rust and have run Redox in QEMU before. You do not need
to know git or this project's scripts: every command is here, and you can
copy and paste it.

## 1. What you need

- **An x86_64 Linux machine**, or a virtual machine or cloud VM on x86_64
  hardware. Debian, Ubuntu, Fedora and Arch work. Redox's cross
  toolchains are built for this kind of host. macOS and ARM machines
  cannot do the full build.
- **About 20 GB of free disk space**: the build folder is about 7 GB, and
  Rust's crate cache takes another 2 GB.
- **Time.** On a 12-core machine with 64 GB RAM the first card took
  7 minutes. That machine already had Rust and the crates in its cache,
  so on a new machine the downloads come on top. After a change to your
  program, the next card takes about 20 seconds.
- **A Raspberry Pi 3 Model B+ or a Raspberry Pi Zero 2 W.** The same card
  works in both. The Raspberry Pi 3 Model B (without "+") has no Ethernet
  driver
  ([#981](https://github.com/redox-rpi/redox-rpi/issues/981)). Other
  models are not supported.
- **A microSD card** of at least 2 GB. Everything on it is erased.
- To see the Pi: an HDMI screen and a USB keyboard, or a 3.3 V USB serial
  adapter. The [getting started guide](https://github.com/redox-rpi/redox-rpi/blob/main/docs/getting-started.md#3-connect-the-pi)
  explains both.

No Pi? Step 6 shows how to run your card in QEMU.

## 2. Set up the Linux machine

Redox's own setup script installs the packages and Rust (with rustup)
that the build needs. `-d` installs only the dependencies: you get the
Redox sources in step 3, from this project.

```bash
curl -sf https://gitlab.redox-os.org/redox-os/redox/raw/master/native_bootstrap.sh -o native_bootstrap.sh
```

```bash
bash -e native_bootstrap.sh -d
```

It asks for your password (for the package manager) and asks before it
installs rustup; the defaults are fine.

Then load Rust into your shell. Do this once in every new terminal, or
log out and in again:

```bash
source ~/.cargo/env
```

Tell git who you are. Step 4 saves your changes with a commit, and git
needs a name and an e-mail address for that. They stay on your machine.

```bash
git config --global user.name "Your Name"
```

```bash
git config --global user.email "you@example.com"
```

## 3. Get the sources of v0.8.0

```bash
git clone https://github.com/redox-rpi/redox-rpi.git ~/redox-rpi
```

This downloads the project, with its whole history, into `~/redox-rpi`.

```bash
cd ~/redox-rpi
```

```bash
git switch -c my-card v0.8.0
```

This makes a branch called `my-card` that starts at the release v0.8.0.
Your own changes go onto this branch. The project's `main` branch stays
untouched, and you always know which release your card is built on.

The Redox sources (kernel, drivers, programs) are not in this folder yet.
The build script downloads them on the first build, at the exact
versions in `config/upstream.lock`, and applies this project's patches.

## 4. Your program as a recipe

Redox builds every program from a **recipe**: a `recipe.toml` that says
where the source is and how to build it. This project adds programs to a
card with an **experiment**, a folder under `patches/experiments/` that
holds recipes and says which packages go onto the card.

### The program

A normal Cargo project. Make it next to the redox-rpi folder:

```bash
cd ~ && cargo new hello && cd ~/redox-rpi
```

Put something into `~/hello/src/main.rs`, for example:

```rust
fn main() {
    println!("Hello from my own Rust program on Redox!");
    println!("Arguments: {:?}", std::env::args().skip(1).collect::<Vec<_>>());
}
```

You can build and run it on Linux with `cargo run` as usual. The Redox
build does not need that.

### The experiment

Make the experiment folder `hello` with a recipe for the program:

```bash
mkdir -p patches/experiments/hello/recipes/other/hello
```

`patches/experiments/hello/config.toml` puts the package onto the card
and builds it from source:

```bash
cat > patches/experiments/hello/config.toml <<'EOF'
[packages]
hello = "source"
EOF
```

`patches/experiments/hello/recipes/other/hello/recipe.toml` says where
the source is. `template = "cargo"` builds it with Cargo for Redox,
linked statically, and installs the binary as `/usr/bin/hello`:

```bash
cat > patches/experiments/hello/recipes/other/hello/recipe.toml <<EOF
[source]
path = "$HOME/hello"

[build]
template = "cargo"
EOF
```

`path` must be the full path to your Cargo project. The `<<EOF` (without
quotes) fills in your home folder for `$HOME`. Check it with
`cat patches/experiments/hello/recipes/other/hello/recipe.toml`.

The names must fit together: the folder `recipes/other/hello`, the name
in `config.toml`, and the package name in your `Cargo.toml`. If you call
your program something else, change all three.

### Commit the experiment

The build script refuses to build when files in `patches/`, `config/`,
`scripts/` or `tools/` have uncommitted changes. That way every card
can be traced back to an exact state of the sources. So save the new
files on your branch:

```bash
git add patches/experiments/hello
```

```bash
git commit -m "hello experiment"
```

`git add` picks the files, `git commit` saves them as a new version on
the branch `my-card`. Do this again whenever you change files in the
experiment folder. Changes to your program in `~/hello` do not need
this: that folder is outside the repository.

### Or: your program in its own git repository

If your program is in a git repository (on GitHub, for example), the
recipe can fetch it from there at a fixed commit:

```toml
[source]
git = "https://github.com/you/hello.git"
rev = "<the full commit hash>"

[build]
template = "cargo"
```

`git log -1 --format=%H` in your program's repository prints the full
hash of its newest commit. After a change to your program: commit and
push it, put the new hash into `rev`, and commit the recipe in
`~/redox-rpi` again.

More about recipes (several crates in one repository, services that
start at boot, patches for Redox): [docs/packages.md](https://github.com/redox-rpi/redox-rpi/blob/main/docs/packages.md).

## 5. Build the card

```bash
scripts/build-image.sh --sdcard --experiment hello
```

- `--sdcard` builds the image that boots from the SD card (the release
  card is built the same way).
- `--experiment hello` adds your experiment. Name each experiment you
  want, each with its own `--experiment`.

At the end it prints a line such as

```
build v0.8.0-1-g1000785e+x6849, manifest /home/you/redox-rpi/build/manifests/sdcard-v0.8.0-1-g1000785e+x6849.toml
```

That is your card's **build ID**: v0.8.0, one commit on top of it, at
commit `1000785e`. The manifest lists every package, patch and
experiment that went into it.

The card is

```
~/redox-rpi/upstream/redox/build/aarch64/sdcard/harddrive.img
```

a 1 GB disk image.

**After a change to your program,** run the same command again. The
build script sees the new source, builds your program again, and writes
a new `harddrive.img`, in about 20 seconds.

## 6. Optional: try it in QEMU first

QEMU's Raspberry Pi 3 machine boots the same card, so you can check your
program before you write a card. You need `qemu-system-aarch64`, `curl`
and `zstd` (the setup script in step 2 installs QEMU).

```bash
scripts/qemu-raspi3b.sh --image upstream/redox/build/aarch64/sdcard/harddrive.img
```

The serial console of the emulated Pi comes up in your terminal. On the
first run the script downloads a prebuilt U-Boot from Redox. After about
25 seconds you see the login prompt. Log in as `root` with the password
`password` and run your program:

```
hello one two
```

Quit QEMU with **Ctrl-A**, then **X**.

To check without typing, for example in a script:

```bash
scripts/qemu-raspi3b.sh --image upstream/redox/build/aarch64/sdcard/harddrive.img --run "hello one two"
```

It boots, logs in as root, runs the command, and saves the whole console
output in `images/qemu-test.log`:

```bash
grep -a Hello images/qemu-test.log
```

Run only one QEMU at a time per folder: each run uses the same copy of
the image in `images/`.

## 7. Write the card and boot the Pi

If you built in a VM or on another computer, first copy `harddrive.img`
to the computer with the card reader.

**Raspberry Pi Imager:** "Choose OS" → "Use custom" → pick
`harddrive.img` → choose the card → write. Skip the offer to change
settings (user name, Wi-Fi): they are for Raspberry Pi OS and do nothing
here.

**Or on the command line** (Linux), if you know which device is the card.
Writing to the wrong device erases that disk:

```bash
sudo dd if=upstream/redox/build/aarch64/sdcard/harddrive.img of=/dev/sdX bs=4M conv=fsync
```

On macOS the card is `/dev/rdiskN` (see `diskutil list`, and unmount it
first with `diskutil unmountDisk /dev/diskN`).

Then, with the power off: card into the Pi, USB keyboard, HDMI and
Ethernet (or the serial adapter), and power on. Above the login prompt
the Pi shows your build ID and the experiments in the card, for example

```
redox-rpi v0.8.0-1-g1000785e+x6849 (sdcard, 2026-12-07T19:44:35Z)
experiments: hello netstack-watch oom-test
```

`netstack-watch` and `oom-test` are test tools that every build except
a release gets (`config/test-experiments.conf`). You can ignore them.

Log in as `root` with the password `password` (or as `user` with no
password) and run

```
hello
```

To switch the Pi off, run `poweroff` and unplug it once the screen is
dark.

## 8. Common errors

| What you see | What to do |
|---|---|
| `cargo: command not found` | Run `source ~/.cargo/env` in this terminal (step 2). |
| `uncommitted changes: ?? patches/experiments/hello/` and the build stops | Commit the experiment (step 4, "Commit the experiment"). |
| `no patches/experiments/<name>` | The name after `--experiment` must be the folder name under `patches/experiments/`. |
| `another build is running in ..., waiting for it` | Only one build runs per folder. It goes on by itself once the other build is done. |
| The build works, but `hello` is not found on the Pi | The build was missing `--experiment hello`. The login screen lists the experiments in the card. |
| `qemu-raspi3b.sh` stops at once, with no image | Give it the card with `--image upstream/redox/build/aarch64/sdcard/harddrive.img`. Without `--image` it looks for the network-boot image, which this guide does not build. |
| A change to your program does not show up | With `path`, run `build-image.sh` again. With `git`, the new commit must be pushed, its hash must be in `rev`, and the recipe must be committed. |
| The Pi 3 Model B has no network | It has no Ethernet driver ([#981](https://github.com/redox-rpi/redox-rpi/issues/981)). Use a Pi 3B+ or a Zero 2 W. |

Something else? Open an [issue](https://github.com/redox-rpi/redox-rpi/issues)
with the build ID, the command you ran and the last lines of its output.
This is an unofficial fork: please report problems here, not to Redox.
