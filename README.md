# Chorus — Releases

Public release binaries and installer for **Chorus**.

The source code lives in the private `chorus` repository. This public mirror
exists so anonymous users can download signed desktop builds (macOS, Windows,
Linux) without authenticating — the private source repo's own release assets are
not reachable anonymously.

![License](https://img.shields.io/github/license/catesandrew/chorus-releases)
![Latest Release](https://img.shields.io/github/v/release/catesandrew/chorus-releases)
![Downloads](https://img.shields.io/github/downloads/catesandrew/chorus-releases/total)

## Downloads

Grab the latest build for your platform from the [Releases](https://github.com/catesandrew/chorus-releases/releases) page:

- **macOS** (Apple Silicon) — `*.app.zip` (signed & notarized Developer ID build)
- **Windows** — `*.exe` (NSIS installer)
- **Linux** — `*.AppImage` or `*.deb`

Each release includes a `SHA256SUMS` file for verifying downloads.

## About

Releases here are published automatically by the source repo's CI
(`desktop-release.yml`) on every `v*` tag. This mirror is maintained by the
`mirror-public-release` job and is not intended for direct contributions.
