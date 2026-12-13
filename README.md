[![](https://img.shields.io/github/v/release/Staticpast/FastAsyncWorldEdit?style=flat-square)](https://github.com/Staticpast/FastAsyncWorldEdit/releases/latest)
[![](https://img.shields.io/github/actions/workflow/status/Staticpast/FastAsyncWorldEdit/build.yml?branch=staticpast&style=flat-square)](https://github.com/Staticpast/FastAsyncWorldEdit/actions/workflows/build.yml)
[![](https://img.shields.io/badge/license-GPL%203.0-blue?style=flat-square)](LICENSE.txt)

# FastAsyncWorldEdit (Staticpast build)

FastAsyncWorldEdit (FAWE) is a fork of WorldEdit for large and fast world edits on Minecraft servers. It processes edits asynchronously, and it supports the WorldEdit commands and API.

This is the Staticpast build of [FastAsyncWorldEdit](https://github.com/IntellectualSites/FastAsyncWorldEdit). Staticpast maintains it for the [SuegoFaults](https://suegofaults.com) servers. It is an unofficial build. IntellectualSites and the FastAsyncWorldEdit team do not make or support it.

## How this build differs from upstream

The `staticpast` branch is an upstream release tag with a small set of patches. [STATICPAST.md](STATICPAST.md) lists each patch and why it exists. The main changes:

- Each release is a GitHub release with a JAR and its sha256 digest, built from the public source in this repository.
- When a new Minecraft version or a bug needs a fix before the next upstream release, the fix goes here first. Each such patch is in [STATICPAST.md](STATICPAST.md).
- It has newer dependencies than the upstream release, where they support the same Java and Minecraft versions.
- The plugin version stays the upstream release number.

## Download

Download `FastAsyncWorldEdit-Paper-<version>-staticpast.jar` from the [latest release](https://github.com/Staticpast/FastAsyncWorldEdit/releases/latest), and put it in the `plugins` folder of the server. Do not install WorldEdit as well: FAWE replaces it.

The first line of each release note gives the newest Minecraft version that the release supports, as `Minecraft up to: <version>`.

## Requirements

- Paper for Minecraft 1.21 or later, up to the version in the release note.
- Java 21 or later. The Minecraft version can need a newer Java: Minecraft 26.x needs Java 25.

This repository does not release the Spigot JAR. Use the upstream release for Spigot.

## Documentation

The upstream documentation applies to this build:

- [Wiki](https://intellectualsites.github.io/fastasyncworldedit-documentation/)
- [Javadocs](https://intellectualsites.github.io/fastasyncworldedit-javadocs/)

The API is the API of the upstream release of the same version. A plugin that uses the API can compile against the upstream artifacts.

## Bug reports

Report a problem with this build in the [issues of this repository](https://github.com/Staticpast/FastAsyncWorldEdit/issues). Do not report it to upstream. If the problem is also in the upstream release, report it to [IntellectualSites/FastAsyncWorldEdit](https://github.com/IntellectualSites/FastAsyncWorldEdit/issues).

## Build

```bash
./gradlew :worldedit-bukkit:shadowJar
```

The build needs JDK 25. The JAR is `worldedit-bukkit/build/libs/FastAsyncWorldEdit-Paper-<version>.jar`. [STATICPAST.md](STATICPAST.md) describes how to follow upstream and how to make a release.

## Credits and licence

FastAsyncWorldEdit is by Empire92, MattBDev, IronApollo, dordsor21, NotMyFault, SirYwell and the FastAsyncWorldEdit contributors. It is based on [WorldEdit](https://github.com/EngineHub/WorldEdit) by sk89q, EngineHub and the WorldEdit contributors. To support the original project, see [IntellectualSites on GitHub](https://github.com/IntellectualSites).

FastAsyncWorldEdit is under the [GNU General Public License version 3](LICENSE.txt). [NOTICE.txt](NOTICE.txt) lists the code it uses from other projects. This build is a modified version. [STATICPAST.md](STATICPAST.md) and the commit history document the changes, and the source of each release is public in this repository.
