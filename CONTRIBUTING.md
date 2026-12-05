# Post a new app to Portable Arch

## Maintainer
1. Branch from `master` using `git switch -c <branch>`
2. Create the package (see [# Package requirements]) under `${arch}/${pkgbase}`
3. Push and open Pull Request

## Outside Contributor
1. Fork our repository
2. Add this repository as a Git remote
3. Fetch all remote (`git fetch --all`)
4. Rebase your current branch onto our repository's master
5. Create the package (see [# Package requirements]) under `${arch}/${pkgbase}`
6. Push and open Pull Request

# Package requirements
All packages submitted to the Portable Arch project must comply with the following requirements:

- It does not contain any content merging into this repository that is considered as copyright infringement material
- It contains a valid .SRCINFO alongside with PKGBUILD
- It has a valid [StashPak](https://github.com/Kimiblock/stashpak) configuration

# Policies for existing packages

- The maintainer MAY keep packages up-to-date, it is their responsibility that such packages SHOULD be kept in a usable state
- Changing packages that is maintained by another maintainer MUST require an approval
- Packages SHOULD provide first class support for the `x86_64` architecture
- Packages MUST pass the pipeline check before merging
- Packages MUST NOT contain any content that is considered as copyright infringement material
- Packages MUST contain a valid [StashPak](https://github.com/Kimiblock/stashpak) configuration
- Packages MUST contain a valid .SRCINFO alongside with PKGBUILD
- Packagers SHOULD fix namcap errors
- Packages MUST be built with the StashPak build system
- Packages MAY require the archlinuxcn devtools and multilib to build
- Packages MUST use the [Portable Packer](https://github.com/Kimiblock/portable-packer) build helper, at least in post package mode