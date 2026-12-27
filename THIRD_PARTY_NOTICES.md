# Third-party notices

Developed by Ryonsagain with AI assistance.

Inspired by [StepMania](https://github.com/stepmania/stepmania), [ITGmania](https://github.com/itgmania/itgmania) and [Simply Love](https://github.com/Simply-Love/Simply-Love-SM5).

## PS3 v1.0 inventory

| Component | Notice / upstream |
|---|---|
| StepMania, ITGmania and Simply Love | Preserve applicable upstream notices for any incorporated code or assets. The project developer confirms that redistribution approval was obtained for reused assets under their applicable GPL licensing. Preserve the original notices and terms. |
| PSL1GHT / ps3dev | [PSL1GHT](https://github.com/ps3dev/PSL1GHT), [ps3toolchain](https://github.com/ps3dev/ps3toolchain); retain applicable library and toolchain notices. |
| FFmpeg 6.1.7 | [Upstream](https://ffmpeg.org/) / [license information](https://ffmpeg.org/legal.html). The installed libavutil archive identifies itself as LGPL-2.1-or-later. The game links static FFmpeg libraries; verify the complete build configuration and provide the applicable license texts, corresponding library source, modifications, and materials or instructions needed to satisfy relinking obligations before binary distribution. |
| zlib 1.3.2 | [Upstream](https://zlib.net/) / [license](https://zlib.net/zlib_license.html). Copyright Jean-loup Gailly and Mark Adler; preserve the notice for the actual bundled version. |
| Mbed TLS 3.6.6 | [Upstream](https://github.com/Mbed-TLS/mbedtls). The Makefile links a custom static TLS library using Mbed TLS configuration headers. The retained Mbed TLS 3.6.6 source tree includes the upstream LICENSE and framework/LICENSE; its local configuration and build files are preserved in the dependency source archive. |
| libogg / libvorbis | [Xiph.Org](https://www.xiph.org/); retain the notices for the linked versions. |
| NVIDIA Cg Toolkit | Host shader build dependency; the private maintenance kit must not be assumed redistributable. |
| Lua / stb | Acknowledged by the project; verify the provenance and licensing of any incorporated code. [Lua](https://www.lua.org/), [stb](https://github.com/nothings/stb). |
| Noto fonts | [Noto](https://github.com/notofonts); identify the actual bundled font versions and include the applicable font notices. |

## Asset rights and release materials

- The project developer confirms that the reused PS4-edition assets were previously cleared for redistribution under the applicable GPL licensing and developer approval. Independent verification of that approval is not represented here.
- Do not include personal song libraries, downloaded song packs, credentials, GrooveStats profile keys or runtime logs.
- Preserve original notices and complete corresponding source/build materials where required by applicable licenses.
- The project license follows the PS4 edition's GPL-3.0-or-later licensing direction for project-owned code. Third-party materials retain their own terms.

The locally verified `Homebrew-Mania-PS3-v1.0-Third-Party-Source.tar.gz` includes the retained FFmpeg 6.1.7, zlib 1.3.2 and Mbed TLS 3.6.6 source trees, license texts and build configurations. The developer reports that this archive, matching application source, `Homebrew-Mania-PS3-v1.0-Build-Support.tar.gz` (open toolchain source, build environment and application relinking objects), and the respective checksums have been attached to the release draft. They are intended to be available alongside the binary on the [release page](https://github.com/ryonsagain/Homebrew-Mania-PS3/releases). The private maintenance kit and proprietary NVIDIA Cg Toolkit are not release assets.

This inventory supplements, rather than replaces, the original license texts and corresponding source obligations.
