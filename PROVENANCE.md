# Provenance

## Game input (not in this repository)

- Power Rangers Dino Thunder, GameCube `GRUE78`, SHA-256 of `main.dol`: `06f94eea5f8341049ac4d3b3aeb8f74206653458f42c3974b6415ba44d543fe9`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished programs, version 0.1.0

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `power-rangers-dino-thunder-grue78-linux-x86_64.run` | `bc3626b03599675dae01766c2a490b95eaba1d2e5cc3517e1475c99f775809e0` |
| Windows x64 | `power-rangers-dino-thunder-grue78-windows-x86_64.exe` | `99e46dcfce1588a6ddddf94519cee19cfcfadd5bfee53cafe13744acad4a33ea` |
| Android arm64 | `power-rangers-dino-thunder-grue78-android-arm64.apk` | `6ca50f560af4703f42349c904e6832cec32841e4e5fb3c0c0455f2a6691fbaa3` |

These record how the programs were made. They don't say how far the game has been played.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `9e01e422b768555d38527932767de7668082ea2d` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.19` |
| Lifter | https://github.com/thebabyhippo303/Nimbus-Lifter | `3afce85e80091062fe991789825548c9d95c1408` |
| SDL 3.4.10 | https://github.com/libsdl-org/SDL | `12b34280415ec8418c864408b93d008a20a6530687ee613d60bfbd20411f2785` (archive SHA-256) |

## Third-party files in this repository

| File | What it is | License |
| :--- | :--- | :--- |
| `launcher/src/stb_truetype.h` | Font drawing, by Sean Barrett | MIT or Unlicense |
| `launcher/src/tnrp_fonts.inc` | The Lato font, by Łukasz Dziedzic | OFL-1.1 |
| `launcher/import/src/launcher/vendor/zstd` | zstd, for compressed discs and the program's own package, by Meta Platforms, Inc. and affiliates | BSD-3-Clause |
| `launcher/import/src/launcher/vendor/lzma` | LZMA SDK, for 7z archives and compressed discs, by Igor Pavlov | LZMA-SDK-9.22 |
| `launcher/import/src/launcher/vendor/bzip2` | bzip2, for compressed discs, by Julian R Seward | bzip2-1.0.6 |
| `launcher/import/src/third_party/unrar` | UnRAR 7.3.2, opens RAR archives. It may not be used to make a RAR archiver, by Alexander Roshal | LicenseRef-UnRAR |

The icons are drawn by a program from the game's name and code. They contain no game art.
