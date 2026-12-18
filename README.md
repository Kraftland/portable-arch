# Portable for Arch

This repository is intended for Arch Linux PKGBUILD scripts.

Warning: Installing a package requires manual inspection: Please verify that the desktop launcher and binaries under `/usr/bin` invokes the Portable Sandbox.

---

# Manual

## Installation:

1. moeOS systems already have this enabled on latest updates
2. Ordinary Arch systems:

- Install `stashpak`

Some packages requires the use of [Arch Linux CN Repository](https://github.com/archlinuxcn/repo)

## Usage:

- `stashpak get <packages>` gets packages from this repository
- `stashpak list` lists locally built packages
- `stashpak update` updates locally built packages

# Background

This repository was created because of AUR's opaque moderation rules, see [An open letter to the AUR community](https://blog.kimiblock.top/2025/09/08/letter-to-aur/).

