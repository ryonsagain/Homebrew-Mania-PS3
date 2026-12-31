# Homebrew Mania — PS3

A native hardware-accelerated four-panel rhythm game for PlayStation 3 homebrew, inspired by [StepMania](https://github.com/stepmania/stepmania), [ITGmania](https://github.com/itgmania/itgmania) and [Simply Love](https://github.com/Simply-Love/Simply-Love-SM5).

Developed by **Ryonsagain with AI assistance**.

## Development baseline

Version 1.0 — initial PlayStation 3 release, December 2026.

**Title ID:** HMAN00079  
**Resolution:** Native 1080p  
**Status:** Initial release published on December 26, 2026 as a public pre-release. Hardware tested by the developer; clean rebuild and package verification completed.

## Features

- Four-panel dance rhythm gameplay with single, versus and double play
- Casual, ITG, Workout and Marathon modes
- Custom controller, USB dance-pad and keyboard gameplay mappings, including L-TEK support
- Customizable player modifiers, persistent profiles and local scores
- Integrated song pack downloads and song management
- Offline-first gameplay with optional GrooveStats integration
- Background video playback, evaluation graphs, animated menus and multiple noteskins
- Cubezzzz — a spinning-cube Easter egg celebrating the original graphics prototype

## License

Homebrew Mania's intended project license follows the PS4 and PS5 editions: **GNU General Public License v3.0 or later (GPL-3.0-or-later)**. See [LICENSE](LICENSE) for the GPL v3 text and [third-party notices](THIRD_PARTY_NOTICES.md) for dependency and asset licensing. Third-party materials retain their applicable licenses; this notice does not grant rights to redistribute materials not owned or authorized by the project. The developer confirms permission for reused assets and has prepared the third-party source and build-support bundles. Third-party materials retain their applicable terms. Matching source and build materials must be made available as required by the applicable licenses.

## Project status

The PS3 edition is a native, independent Homebrew Mania build. The refreshed v1.0 package (128 MB), matching source archive and private maintenance DevKit passed checksum verification. A clean compile/link and complete package rebuild succeeded after restoring the Cg library path. The maintenance development kit is preserved privately.

See [credits](CREDITS.md), [changelog](CHANGELOG.md) and [development notes](docs/DEVELOPMENT.md).

## Upstream projects and acknowledgments

- [StepMania](https://github.com/stepmania/stepmania) — foundational four-panel rhythm game, chart formats and gameplay conventions. [Website](https://www.stepmania.com/).
- [ITGmania](https://github.com/itgmania/itgmania) — gameplay, timing and evaluation reference. [Website](https://www.itgmania.com/).
- [Simply Love](https://github.com/Simply-Love/Simply-Love-SM5) — theme, interface and visual design reference.
- [PSL1GHT](https://github.com/ps3dev/PSL1GHT) and [ps3dev](https://github.com/ps3dev/ps3toolchain) — native PlayStation 3 development tools.
- [FFmpeg](https://ffmpeg.org/), [Xiph.Org](https://www.xiph.org/), [zlib](https://zlib.net/) and [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) — multimedia, compression and networking libraries.

Thank you to the developers, artists and contributors of these projects. Homebrew Mania is an independent homebrew project, not an official release of these projects. Third-party code and assets remain subject to their respective licenses; acknowledgments do not replace required license notices or source obligations.

## Public release

Version 1.0 is the initial PS3 release. The final credits-only build has been packaged and checksum-verified locally. [Homebrew Mania PS3 v1.0](https://github.com/ryonsagain/Homebrew-Mania-PS3/releases/tag/v1.0) is now publicly available as a pre-release. The developer reports that the binary, project source, third-party source, build-support archive and their checksums are included.

- [Download v1.0 — official release](https://github.com/ryonsagain/Homebrew-Mania-PS3/releases/tag/v1.0)
- [Installation guide](INSTALL.md)
- [Changelog](CHANGELOG.md)

Install the PKG through your compatible PS3 homebrew environment. Organize your own authorized song library under `/dev_hdd0/StepMania/Songs/`. No song packs are distributed by this repository.

## Related projects

- [Homebrew Mania for PS4](https://github.com/ryonsagain/Homebrew-Mania) — [Releases](https://github.com/ryonsagain/Homebrew-Mania/releases)
- [Homebrew Mania for PS5](https://github.com/ryonsagain/Homebrew-Mania-PS5) — [Releases](https://github.com/ryonsagain/Homebrew-Mania-PS5/releases)
- [Homebrew Mania Lite for Nintendo 3DS](https://github.com/ryonsagain/Homebrew-Mania-Lite) — [3DS v1.1](https://github.com/ryonsagain/Homebrew-Mania-Lite/releases/tag/v1.1)
- [Homebrew Mania Lite for Nintendo DSi](https://github.com/ryonsagain/Homebrew-Mania-Lite) — [DSi v1.0](https://github.com/ryonsagain/Homebrew-Mania-Lite/releases/tag/dsi-v1.0)

**Luna Arrows / Starburst — creative design with ChatGPT (OpenAI).**
