# The source code of ffmpeg.exe and ffprobe.exe

MotionReels ships FFmpeg 9.1, "essentials" build, published by gyan.dev on 20 November 2026,
unmodified. It is licensed under the GPL version 3 or later. This folder says what it was
built from. The packages are offered for download beside MotionReels.

| File | What it is |
|---|---|
| `SOURCES.json` | Every source package: version, official address, SHA-256 |
| `configuration.txt` | The build's own statement of its compiler and options |
| `PUBLISHER-README.txt` | The publisher's list of libraries and versions |
| `patches/` | Changes the build scripts make to four of the libraries |
| `archives/` | The packages themselves. Only in the download, not inside MotionReels |

## How we know it matches

- FFmpeg itself: the publisher names commit `74e4393595`, which is the commit tagged n9.1. The
  official 9.1 package is signed by the FFmpeg project.
- The build system is recognisable from folder names left inside the program: it is
  media-autobuild_suite, with ready-made parts from the MSYS2 project. The program was made on
  20 November 2026 at 05:00 UTC, and the scripts and patches included are the ones of that moment.
- Most libraries come from their own repositories. The publisher's list names the exact commit, and
  the messages inside the program were compared with the messages in each package.
- GnuTLS 3.8.13, Nettle 4.0, OpenSSL 3.6.5, zlib 1.3.2, Expat 2.10.0, libsodium 1.0.22, libssh 0.12.2,
  nghttp2 1.71.0, libunibreak 5.1 and pixman 0.44.2 name themselves in the program.
- The MSYS2 packages are the source packages MSYS2 published: the original package, its recipe and its
  patches together. The versions the program names fit only MSYS2 as it stood between 2 and 7 November
  2026, so the parts that carry no version are the ones of those days: Brotli, bzip2, GMP, GSM, LAME,
  libiconv, libtasn1, libunistring, mingw-w64, OpenCORE AMR, OpenJPEG, XZ, Xvid, ZeroMQ and Zstandard.
- Fontconfig is 2.18.4: the program has a message that is new in that version.
- GnuTLS, libidn2, libpsl and pixman are the very files the build scripts ask for, by checksum.
- The compiler is GCC 16.2.0, MSYS2 revision 6, by the program's own statement.
- SDL is in the publisher's list and not in these two programs: it is for the player, ffplay, which
  MotionReels does not ship. libpng is not in them either.
- AMF, NVIDIA's headers, AviSynth and VapourSynth are header files only. The programs would load those
  products if a PC had them. MotionReels never asks for them.

## What cannot be proven

- That the exact same file could be built again: the publisher's own settings are not known in full.
- The commits of libogg and libxml2, which leave no version in the program. They are the newest of
  the build date, which is what the scripts fetch.

## Rebuilding

Install media-autobuild_suite at the included commit, choose the options in `configuration.txt`,
and place the packages from `SOURCES.json` in its `build` folder. The MSYS2 packages are built from
the recipes inside them with `makepkg-mingw`.
