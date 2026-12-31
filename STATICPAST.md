# Staticpast build of FastAsyncWorldEdit

This fork builds FastAsyncWorldEdit for the SuegoFaults Minecraft servers (https://suegofaults.com). The `staticpast` branch is the upstream release tag 2.16.3 plus the patches below.

## Patches on top of the upstream tag

- Dependencies: lz4-java 1.17.1, Paster 1.1.9, Towny 0.103.3.2, PlotSquared 7.7.0, checker-qual 4.5.0, Mockito 5.25.0, Shadow 9.6.1, run-paper 3.2.0 and Gradle 9.9.4. The Shadow and Paster updates are upstream commits 7a78df103 and a1bbe436e. Only lz4-java and Paster are in the JAR, and Paper 26.3 loads its own lz4-java 1.10.1 instead of it.
- `settings.gradle.kts` builds only the adapter for Minecraft 26.4. The sources of the other adapters stay in the repository. For a new Minecraft version, change this list to the adapter of that version. Publish that release only when the servers move to the new version: SuegoFaults installs the newest release on every server whose version is at or below the "up to" version.
- Minecraft 26.4: the adapter of upstream pull request 3761, which is not merged. Drop it when the base tag has a 26.4 adapter.
  - It also has three later changes of that pull request: the lock-order deadlock fix (bf4f15d60), `canSurvive` in `canPlaceAt` (from ffdf035eb) and Minecraft 26.4.1 (from 5121dc6ce).
- Fixes from upstream `main`: the tree generator (547751987), the `#surfaceangle` mask (a251e2744) and PlotSquared plot clearing (21f892e8b). Drop them when the base tag has them.
- Minecraft 26.4 stores a biome for each block, not for each 4x4x4 cube. The upstream adapter still reads and writes 64 biomes for each section, so a biome edit loses the other biomes of the section. This fork reads and writes all 4096. Before you drop this patch, check that the upstream adapter does too.
  - FastAsyncWorldEdit itself still works in 4x4x4 cubes. A biome edit, an undo, a copy or a schematic gives each cube one biome, as on 26.3.
- `README.md` describes this build: an unofficial build, how it differs from upstream, its releases and where to report bugs. It keeps the credits and the licence notice of upstream.
- No upstream workflows, issue templates, `CODEOWNERS`, Renovate or release drafter configuration. They are for the upstream project. `upload-release-assets.yml` also has no owner check, so it would add a second JAR to each release of this fork.
- `.github/workflows/build.yml` builds and tests the `staticpast` branch. Each action is pinned to a commit SHA, the token can only read, and the checkout keeps no credentials.
- `.github/dependabot.yml` opens weekly pull requests for the GitHub Actions SHAs and the Gradle dependencies, except the libraries below.

Keep one commit per patch. Then a rebase drops a patch that upstream already has, or you drop its commit.

## Libraries that stay at the upstream version

- Piston 0.5.11 and WorldGuard 7.0.17: the newer versions need Java 25. Upstream supports Java 21 and keeps these versions. This build follows upstream, so the command library and the API stay the same.
- zstd-jni 1.4.8-1: upstream keeps this version. FastAsyncWorldEdit uses it only for a compression level above 6.
- Guava, Gson, fastutil, SnakeYAML, log4j and the Paper API: the server provides them. The versions are those of the oldest supported Minecraft version.

## Follow upstream

```bash
git fetch upstream --tags
git rebase --onto <new upstream tag> <old upstream tag> staticpast
# Re-check each patch: drop it when upstream already has the change.
```

Follow upstream release tags, not `main`.

## Build and release

```bash
./gradlew :worldedit-bukkit:shadowJar
cp worldedit-bukkit/build/libs/FastAsyncWorldEdit-Paper-<version>.jar FastAsyncWorldEdit-Paper-<version>-staticpast.jar
gh release create <version>-staticpast.<n> FastAsyncWorldEdit-Paper-<version>-staticpast.jar \
  --target <full commit SHA> --title "<title>" --notes "Minecraft up to: <newest supported version>"
```

The first line of the release notes must be `Minecraft up to: <version>`. SuegoFaults reads it to know which Minecraft versions a release supports. The asset name ends in `-staticpast.jar`. GitHub gives each asset a sha256 digest.
