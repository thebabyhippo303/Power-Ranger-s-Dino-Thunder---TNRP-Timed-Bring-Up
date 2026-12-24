# Provenance

## Game input (not in this repository)

- Power Rangers Dino Thunder, GameCube `GRUE78`, SHA-256 of `main.dol`: `06f94eea5f8341049ac4d3b3aeb8f74206653458f42c3974b6415ba44d543fe9`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished programs, version 0.1.1

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `power-rangers-dino-thunder-grue78-linux-x86_64.run` | `6039f47d729dce555d1e84203a710d74f8b5946dc51365876a6cf01502826d41` |
| Windows x64 | `power-rangers-dino-thunder-grue78-windows-x86_64.exe` | `16f01305a7936e3563911dcc58b67c101d25e7c9e6b1c7ec958fa435cf614106` |
| Android arm64 | `power-rangers-dino-thunder-grue78-android-arm64.apk` | `4b5eee3b265e49a0042fff1f2844586b29fb46121f7ba164c02000365fda91ed` |

These record how the programs were made. They don't say how far the game has been played.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `5edcd97a8040bb4d02544514998df20b15785244` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.21` |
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
