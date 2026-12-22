---
name: install-script
description: Conventions for a project's install.sh, the environment variables it takes, and the package.json scripts that go with it (build, install:local, desktop:install, desktop:dev). Use whenever you write or change an install script or a curl-pipe-sh installer, release binaries or checksums, the install section of a README or docs, or package.json scripts for building, installing or running a project from its checkout.
---

# Install script

Every tool installs the same way, so the README's install section is one
line, and trying a change from a checkout is one command:

```sh
curl -fsSL https://raw.githubusercontent.com/<owner>/<repo>/main/scripts/install.sh | sh
```

## What install.sh does

- **POSIX `sh`, `set -eu`**, and only tools every Mac and Linux box has
  (curl or wget, uname, sha256sum or shasum, mktemp, mv).
- **Downloads a prebuilt binary** from the GitHub release: the asset
  `<name>-<os>-<arch>` (`darwin` or `linux`, `x64` or `arm64`). Nothing is
  compiled and no runtime is needed on the user's machine.
- **Checks it against `SHA256SUMS`** from the same place, and refuses on a
  mismatch or when no checksum tool exists. Then runs it with `--version`
  before installing, so a binary that cannot start is never installed.
- **Installs to `~/.local/bin/<name>`, without sudo**, through a temporary
  name in the same folder so the final move is atomic. It never edits shell
  startup files: when the folder is not on `PATH` it prints the line to add.
- **Safe to run again.** Upgrading is the same command. A file in the way
  that is not this tool is refused, not replaced.
- **Cleans up on every exit**, and ends by printing the one next step.
- **The header comment is the documentation**: what the script does, step
  by step, and every variable. People read it before piping it to `sh`.
- **The body is one `main` function called on the last line**
  (`{ main "$@"; }`), so a download cut short runs nothing.
- **Private repository:** download through `gh` when it is signed in, and
  say so plainly when an anonymous download is refused.

## Environment variables

Settings are environment variables, prefixed with the tool's name in
capitals, all optional. No flags: with `curl | sh` a variable is easier to
pass than an argument (the version may also be the one argument).

| Variable | What | Default |
|---|---|---|
| `<NAME>_VERSION` | Release tag to install, e.g. `v0.2.0` | latest |
| `<NAME>_INSTALL_DIR` | Folder the binary goes in | `~/.local/bin` |
| `<NAME>_DOWNLOAD_URL` | Folder that holds the binaries and `SHA256SUMS`, used as it is: `https://`, or `file://` for a local build | the GitHub release |
| `<NAME>_OVERWRITE=1` | Replace a file at the destination that is not this tool | off |

`<NAME>_DOWNLOAD_URL=file://$PWD/dist sh scripts/install.sh` is the one that
matters most: it installs a local build through the real installer, checksum
check included. No release is needed to try a change, and the installer gets
exercised every time someone develops. A local source skips nothing: the
build writes `SHA256SUMS` next to the binary.

An existing repo keeps the variable names it has. Add a variable only for
something a user or a test needs, and list it in the header.

## package.json scripts

Every way of installing that the docs offer has a script that does the same
from a checkout. Installing from source is then `git clone`, `bun install`,
`bun run install:local`.

| Script | Does |
|---|---|
| `dev` | Runs the tool from source (`bun run dev -- <args>`) |
| `build` | This machine's binary into `dist/` |
| `build:release` | Every target plus `SHA256SUMS`: what the release workflow uploads |
| `install:local` | Builds, then runs `scripts/install.sh` with `<NAME>_DOWNLOAD_URL=file://...` at that build |
| `test:release` | Runs `install.sh` for real against a local stand-in for the release, into a temp folder |

When the project has a desktop app:

| Script | Does |
|---|---|
| `desktop:dev` | Runs the app from the checkout and reloads as files change, with its own data folder so it never touches the installed one |
| `desktop:install` | Builds the app and puts it in `/Applications` |
| `desktop:package` | Builds the app that gets distributed |

## Releases

A tag `vX.Y.Z` that equals the version in `package.json` starts the release
workflow: build every target, sign and notarize the macOS binaries, run them
on a real Mac, upload the binaries and `SHA256SUMS`. The `release-product`
skill has the details. A local build is signed ad hoc and needs no
credentials.
