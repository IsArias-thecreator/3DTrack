# Building 3DTrack

## Requirements

- devkitPro with devkitARM and MSYS2
- `3ds-zlib` and `3ds-mbedtls` portlibs
- The prebuilt FFmpeg, libcurl, nghttp2, brotli and patched libctru libraries in `library/`

## Build `.3dsx` and `.cia`

From the devkitPro MSYS2 terminal:

```bash
cd /c/3DTube-Music
powershell.exe -NoProfile -ExecutionPolicy Bypass -File resource/art/make_art.ps1
make clean
make cia
```

This creates `3DTrack.3dsx` and `3DTrack.cia`. `make cia` uses the release CIA recipe; the normal `make` target
also creates an additional `_dev.cia` file.

Test over the network with `3dslink -a <3DS-IP> ./3DTrack.3dsx`. Install the CIA with FBI. Both packages use a
separate title ID and store app data in `/3ds/3DTrack/`. The in-app updater stays disabled until a 3DTrack release
feed is configured.

## Versioning

For a release, keep these values aligned:

- `DEF_CURRENT_APP_VER` and `DEF_CURRENT_APP_VER_INT` in `source/definitions.hpp`
- `APP_VER` in the `Makefile` (`major * 1024 + minor * 16 + patch`)
- The newest section in `CHANGELOG.md`

## Artwork

`resource/art/make_art.ps1` generates the 48×48 HOME Menu icon, 256×128 banner and large preview. The banner sound
is `resource/banner.wav`; the 3DS HOME Menu can cache a previously installed banner.

## Source checks

`python Docs/tools/check_strings.py` reports missing or unused localization keys. Playback, stream-client and lyrics
changes require testing on a real 3DS because the emulator does not reproduce the network and audio path reliably.
