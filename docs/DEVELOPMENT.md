# Development

Baseline: Homebrew Mania PS3 v1.0, title ID HMAN00079.

The native PS3 branch uses PSL1GHT / ps3dev, an RSX renderer, FFmpeg 6.1.7, libogg/libvorbis and a custom TLS library. NVIDIA Cg is used by the host shader build process.

The developer maintains a small, private Linux development kit with the final workspace, compiler, dependencies, build environment script and verified release artifacts. Historical experimental revisions are no longer needed for ordinary maintenance.

## Build recovery

The retained workspace is `Homebrew-Mania-PS3-DevKit/workspace/tests/RC3C-1080P`. After restoring the private maintenance kit and its matching source archive, place the source at the retained workspace path and configure local dependency paths. The development environment includes the bundled Cg library path. A clean compile and full 128 MB package rebuild from the retained workspace succeeded on December 26, 2026. A fully independent restore/rebuild from the archive alone has not yet been verified.

The verified packaging command (on the original Linux maintenance environment) is:

```bash
ROOT="$HOME/Homebrew-Mania-PS3-DevKit"
source "$ROOT/tools/environment.sh"
cd "$ROOT/workspace/tests/RC3C-1080P"
make -j1 pkg PKGFILES="$PWD/pkgfiles" \
    HM_FFMPEG="$ROOT/third_party/ffmpeg-6.1.7-ppu/install-audio"
```

The explicit `PKGFILES` path is essential: omitting it can create a package containing only the executable and not the game assets.

## Runtime data

Songs: `/dev_hdd0/StepMania/Songs/`

Configuration and runtime data are maintained under the `/dev_hdd0/StepMania/` hierarchy.

Do not publish private development archives, proprietary build tools, credentials, profiles, logs, song libraries or unreviewed assets. The PS4 and PS5 versions are separate projects.

See [third-party notices](../THIRD_PARTY_NOTICES.md), [credits](../CREDITS.md) and [changelog](../CHANGELOG.md).
