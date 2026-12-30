# Witty Arch Linux AUR Packages

[![CI](https://github.com/witty-terminal/aur-package/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/witty-terminal/aur-package/actions/workflows/ci.yml)
[![Witty Release](https://img.shields.io/github/v/release/witty-terminal/witty?include_prereleases&style=flat&color=6546EF&label=witty)](https://github.com/witty-terminal/witty/releases/latest)

Official GitHub repository and CI mirror for the Arch Linux AUR definitions of
the [Witty](https://github.com/witty-terminal/witty) terminal emulator.

Track upcoming releases and milestones on the
[Witty Roadmap](https://github.com/orgs/witty-terminal/projects/1).

| Package | Type | Architecture | Command |
|---|---|---|---|
| `witty-bin` | Prebuilt binary tarball | `x86_64`, `aarch64` | `yay -S witty-bin` |
| `witty` | Source build (SBOM-pinned V `0.5.3`, `vc`, and `vlang/ui`, `--system`) | `x86_64`, `aarch64` | `yay -S witty` |

Both packages provide `witty` and conflict with each other; install one.

> Note: `witty` bootstraps the exact V `0.5.3` and `vc` commits from the upstream release SBOM
> because AUR `vlang` (`0.5.2-1`) is incompatible with `witty 0.0.14`.

## Install

With `yay` or `paru`:

```bash
yay -S witty-bin   # prebuilt binary (fast install)
yay -S witty       # build from source with SBOM-pinned V 0.5.3, vc, and vlang/ui
```

## Local Build and Verification

```bash
cd witty-bin
makepkg -si
witty --version
witty +list-themes --plain
```

## Automated Release Sync and AUR Publishing

[`.github/workflows/sync-release.yml`](.github/workflows/sync-release.yml)
triggers on `repository_dispatch` (`new-release`), a daily `schedule`, or
manual `workflow_dispatch`, updates both `witty` and `witty-bin`, regenerates
`.SRCINFO` inside `archlinux:latest`, and opens a release PR from
`release/<version>`.

### Release Verification

- `witty-bin`: `scripts/verify-release.sh` supports `WITTY_REPO` overrides and enforces
  fail-closed `REQUIRE_SIGNATURES=1` verification by default (`SHA256SUMS` + Cosign Sigstore
  bundle + SLSA provenance via `gh attestation verify`). For legacy unsigned releases (such as
  `0.0.8`), pass `REQUIRE_SIGNATURES=0` explicitly to verify against GitHub release asset digests
  and `sha256sum`.
- `witty` (source): for `0.0.9`, builds against the exact V, `vc`, and `vlang/ui` commits pinned
  in `witty/.github/scripts/{install-v.sh,install_ui.vsh,install-ui.sh}` and `patch-v.sh` (guarded
  when absent). For upcoming releases that drop V compiler patches in `witty`, `sync-release.yml`
  transitions to unpatched upstream V (`vlang`) automatically.
- When `AUR_SSH_PRIVATE_KEY` is configured in repository or organization secrets,
  `sync-release.yml` also pushes updates directly to
  `ssh://aur@aur.archlinux.org/<pkg>.git`.
