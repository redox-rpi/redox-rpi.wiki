# Packages

A Redox card installs and updates software with `pkg`. Our release cards ask
our own package repository first and the Redox repository for the rest.
Plans and open points: [#1135](https://github.com/redox-rpi/redox-rpi/issues/1135)
(the repository holds every image package) and
[#1134](https://github.com/redox-rpi/redox-rpi/issues/1134) (desktop and
games installed with pkg).

## Our repository: redox-rpi/pkg

- One GitHub release of [redox-rpi/pkg](https://github.com/redox-rpi/pkg/releases)
  per redox-rpi release, with the same name as the release (for example
  `v0.9.0`).
- Its assets are a **flat repository**: `repo.toml` (the index, package
  name = blake3), `id_ed25519.pub.toml` (our public key), and for each
  package `<name>.pkgar` and `<name>.toml`, all in one directory.
- It holds every package installed on the release image, built from the
  release commit, so the hashes in `repo.toml` are the hashes the card has
  in `/etc/pkg/packages.toml`. Packages from upstream that the image takes
  as binaries are published too, as the image's installer took them.
- Every package is signed with the redox-rpi repository key. The secret
  key stays on the build host.

## How pkg finds packages on a card

Two files in `/etc/pkg.d`, read in name order:

| File | Line | Repository |
|---|---|---|
| `40_redox-rpi` | `flat https://github.com/redox-rpi/pkg/releases/download/<release>` | ours |
| `50_redox` | `https://static.redox-os.org/pkg` | Redox |

A package that is in our release comes from ours; any other package comes
from the Redox repository. The `flat` line is a redox-rpi change to pkg
(`patches/pkgutils`); upstream pkg reads only the directory layout of
`static.redox-os.org`.

`/etc/pkg/hold` (experiment `pkg-hold`) names packages that only our
repository may replace: `base`, `base-initfs`, `bootloader`, `kernel`,
`relibc` and `pkgutils`, each with `github.com`. Without the hold, a newer
`kernel` or `relibc` from the Redox repository would replace our Pi builds.

Both files come from the experiments `pkg-hold` and `pkg-repo`, which are
release options.

## pkg on a release card

- **`pkg install <name>`** of a package that is not on the card: from our
  repository if it is there, else from the Redox repository. Upstream
  packages are built against upstream relibc.
- **`pkg update`** compares the blake3 of each installed package
  (`/etc/pkg/packages.toml`) with the repository's `repo.toml` and replaces
  only the packages whose hash differs. On a card of the same release every
  hash is equal, so it replaces nothing.
- Replacing a package checks two signatures: the new archive with the key
  of the repository it comes from, and the installed copy's header
  (`/var/lib/packages/<name>.pkgar_head`) with the key of the repository it
  was installed from (`[pubkeys.*]` in `/etc/pkg/packages.toml`; `local`
  for what the image installed).
- `pkg info <name>` shows which repository a package comes from (`remote`,
  `remote_path`).
- `pkg` needs the clock for HTTPS; the release card sets it with
  `timesync`.

## A card that took upstream packages

`pkg update` records the remote of a package when it first installs it and
keeps that name when it later replaces the package with one from another
repository ([#1141](https://github.com/redox-rpi/redox-rpi/issues/1141)).
The installed header is then signed with the other repository's key, and
the next update of that package stops with

    error: pkgar error: Dryoc Error: authentication failed

This happens on a card whose `pkg update` took packages from the Redox
repository because our release did not have them yet (v0.9.0 cards updated
before the full package release on 2026-12-13). Check one package: the
`remote` of `[installed.<name>]` in `/etc/pkg/packages.toml` and the first
bytes of the header's signing key,

    grep -A3 "installed.bzip2]" /etc/pkg/packages.toml
    od -An -tx1 -j64 -N4 /var/lib/packages/bzip2.pkgar_head

`remote = "local"` with `57 8b 09 da` (the Redox repository's key) is
such a card. **Repair: write a fresh card of the same release.** Files in
`/home` and on the data partition are lost with the card, so copy them off
first.

## How a release publishes it

After the release build, on the build host:

```bash
scripts/publish-pkg-repo.sh --flat --out <dir> <every package of the image>
```

- The package list is the `[installed]` table of the image's
  `/etc/pkg/packages.toml`.
- The script unpacks each package from the build's local repository and
  packs it again, signed with the redox-rpi key. The blake3 in `repo.toml`
  covers the entries (paths, modes, contents), not the signature, so it
  stays the hash the card has.
- **Run it with `umask 000`.** Unpacking applies the umask to file modes;
  with the usual `022` or `002`, a file with mode `0666` (Sopwith's
  `var/games/sopwith/hiscores.txt`) changes, and so does the package's
  hash. The script should keep the modes itself
  ([#1135](https://github.com/redox-rpi/redox-rpi/issues/1135)).
- Check before the upload: every `[installed]` hash of the image equals the
  one in the new `repo.toml`.
- Upload the package files first and `repo.toml` last, so the index never
  names a file that is not there. After replacing an asset, GitHub may serve
  the old file under the download link for some minutes.

The release checklist (`docs/releases/v<version>-checklist.md` in
redox-rpi) has the step; the release process is in
[docs/release-process.md](https://github.com/redox-rpi/redox-rpi/blob/main/docs/release-process.md).
