# Develop Rust software for redox-rpi

This page takes a Rust program of your own onto a Raspberry Pi running
Redox: as a package that the build puts onto the card. You try it in
QEMU first, then make a card.

You should know Rust. Set up the build machine and get the sources as in
[Make a Redox boot SD card](Make-a-Redox-SD-card), steps 1 to 3.

## How a program gets onto the card

Redox builds every program from a **recipe**: a `recipe.toml` that says
where the source is and how to build it. The result is a **package**. The
image config lists the packages that go into the image.

This project adds packages with an **experiment**: a folder under
`patches/experiments/` with recipes and a `config.toml` that lists the
packages. `scripts/build-image.sh --experiment <name>` builds them into
the image. Your program stays in its own folder or repository.

## 1. The program

A normal Cargo project, next to the redox-rpi folder:

```bash
cd ~ && cargo new hello && cd ~/redox-rpi
```

`~/hello/src/main.rs`, for example:

```rust
fn main() {
    println!("Hello from my own Rust program on Redox!");
    println!("Arguments: {:?}", std::env::args().skip(1).collect::<Vec<_>>());
}
```

`cargo run` on Linux works as usual. The Redox build does not need it.

## 2. The experiment and the recipe

```bash
mkdir -p patches/experiments/hello/recipes/other/hello
```

`config.toml` puts the package into the image and builds it from source:

```bash
cat > patches/experiments/hello/config.toml <<'EOF'
[packages]
hello = "source"
EOF
```

`recipe.toml` says where the source is. `template = "cargo"` builds it
with Cargo for Redox (`aarch64-unknown-redox`) and installs the binary as
`/usr/bin/hello`:

```bash
cat > patches/experiments/hello/recipes/other/hello/recipe.toml <<EOF
[source]
path = "$HOME/hello"

[build]
template = "cargo"
EOF
```

- `path` must be the full path to your Cargo project. `<<EOF` (without
  quotes) fills in your home folder for `$HOME`.
- The names must fit together: the folder `recipes/other/hello`, the name
  in `config.toml` and the package name in `Cargo.toml`.

Commit the experiment. The build refuses uncommitted changes in
`patches/`, so every image can be traced back to its sources:

```bash
git add patches/experiments/hello
```

```bash
git commit -m "hello experiment"
```

Do this again after each change in the experiment folder. Changes to your
program in `~/hello` need no commit: that folder is outside the
repository.

### Or: your program in its own git repository

```toml
[source]
git = "https://github.com/you/hello.git"
rev = "<the full commit hash>"

[build]
template = "cargo"
```

After a change: push your program, put the new hash into `rev`, commit
the recipe.

### More than a single binary

For a workspace, a service that starts at boot, a patch to make a crate
work on Redox, or static linking, see
[docs/packages.md](https://github.com/redox-rpi/redox-rpi/blob/main/docs/packages.md).
It also lists what to check when you port a program: crypto backends,
async runtimes, Unix sockets, IPv6, where to write files.

## 3. Try it in QEMU

The fastest loop is the SD card image in QEMU's Raspberry Pi 3 machine:

```bash
scripts/build-image.sh --sdcard --experiment hello
```

```bash
scripts/qemu-raspi3b.sh --image upstream/redox/build/aarch64/sdcard/harddrive.img
```

The script brings its own U-Boot and boots the image. After about 25
seconds the login prompt comes up. Log in as `root`, password `password`,
and run

```
hello one two
```

Quit QEMU with **Ctrl-A**, then **X**.

Without typing, for a script:

```bash
scripts/qemu-raspi3b.sh --image upstream/redox/build/aarch64/sdcard/harddrive.img --run "hello one two"
```

```bash
grep -a Hello images/qemu-test.log
```

After a change to your program, run `build-image.sh` again: it rebuilds
only your package, in about 20 seconds. Run one QEMU at a time per
folder.

This `harddrive.img` is for QEMU only. It has no Raspberry Pi firmware
and does not boot on a Pi.

## 4. Make a card with your program

As in [Make a Redox boot SD card](Make-a-Redox-SD-card), steps 4 and 5,
with your experiment added:

```bash
scripts/build-image.sh --release-netboot --experiment hello
```

```bash
scripts/make-sdcard.sh --direct upstream/redox/build/aarch64/release-netboot/harddrive.img --card-root --out build/my-card.img
```

Write `build/my-card.img.xz` to a card and boot the Pi. The login screen
shows the build ID and the experiments, for example

```
experiments: hello netstack-watch oom-test
```

(`netstack-watch` and `oom-test` are test tools that every build without
`--release` gets.) Log in and run `hello`.

## 5. Install your program later with `pkg`, from your own repository

You don't have to build a new card for every program. A card without
your program can install it later with `pkg`, Redox's package manager,
from a package repository of your own.

`pkg` reads the files in `/etc/pkg.d/` in name order. Each holds the URL
of a repository; the card has `50_redox` with Redox's own
(`https://static.redox-os.org/pkg`). A repository is a folder on a web
server:

```
id_ed25519.pub.toml                  the public key of the repository
aarch64-unknown-redox/repo.toml      the index: package = hash
aarch64-unknown-redox/hello.pkgar    the package
aarch64-unknown-redox/hello.toml     its description
```

`pkg` fetches the public key from the repository itself and checks every
package against it. So adding a URL to `/etc/pkg.d/` means trusting that
server: use your own, in your own network.

### Make the repository

Build once with your experiment (step 3 or 4 builds the package). The
build leaves the package in `upstream/redox/repo/aarch64-unknown-redox/`,
signed with the key in `upstream/redox/build/`. Copy it right after that
build: the next build without the experiment removes the package from
there again. Copy it into a folder of its own:

```bash
mkdir -p ~/myrepo/aarch64-unknown-redox
```

```bash
cp upstream/redox/repo/aarch64-unknown-redox/hello.{pkgar,toml} ~/myrepo/aarch64-unknown-redox/
```

```bash
cp upstream/redox/build/id_ed25519.pub.toml ~/myrepo/
```

Write the index with the package's hash (the `blake3` line of
`hello.toml`):

```bash
printf '[packages]\nhello = "%s"\n' "$(sed -n 's/^blake3 = "\(.*\)"/\1/p' ~/myrepo/aarch64-unknown-redox/hello.toml)" > ~/myrepo/aarch64-unknown-redox/repo.toml
```

Serve the folder, for example with Python's web server:

```bash
cd ~/myrepo && python3 -m http.server 8000
```

### Install on the Pi

On the Pi, as `root`, with the network up (`192.0.2.10` stands for the
address of your build machine):

```
echo http://192.0.2.10:8000 > /etc/pkg.d/10_mine
```

```
pkg install hello
```

```
hello
```

`10_mine` comes before `50_redox`, so `pkg` asks your repository first and
Redox's for everything else. On a card made with `--card-root` the
program stays after a reboot.

In QEMU (step 3), add `--usb-net` to `qemu-raspi3b.sh`. Your build
machine is then `10.0.2.2` for the guest.

After a change to your program: build again, copy the new `hello.pkgar`
and `hello.toml`, write `repo.toml` again, and on the Pi run
`pkg install hello` once more.

### Key and packages from the same folder

Each redox-rpi folder makes its own key on its first build
(`upstream/redox/build/id_ed25519.toml`). The public key in your
repository must be the one the packages were signed with, so copy the
packages and `id_ed25519.pub.toml` from the same folder. If you build in
a new folder, copy all of them again.

A public redox-rpi repository with this project's packages per release
is being set up in [redox-rpi/pkg](https://github.com/redox-rpi/pkg).

## Common errors

| What you see | What to do |
|---|---|
| `uncommitted changes: ?? patches/experiments/hello/` | Commit the experiment (step 2). |
| `no patches/experiments/<name>` | The name after `--experiment` must be the folder name. |
| `hello` is not found on the Pi | The build was missing `--experiment hello`; the login screen lists the experiments. |
| A change to your program does not show up | With `path`, run `build-image.sh` again. With `git`, push, update `rev`, commit the recipe. |
| `qemu-raspi3b.sh` stops at once, with no image | Give it `--image upstream/redox/build/aarch64/sdcard/harddrive.img`. |
| The Pi stays black | You wrote a `harddrive.img`. Write the card from `make-sdcard.sh` (step 4). |

Questions or problems: open an
[issue](https://github.com/redox-rpi/redox-rpi/issues) with the build ID,
the command and the last lines of its output.
