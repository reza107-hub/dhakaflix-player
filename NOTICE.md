# Third-party notices

DhakaFlix Player is licensed under the GNU General Public License v3.0
(see `LICENSE`). It includes or uses the components below. Their licences
are compatible with GPL-3.0.

## Playback engine (bundled in the Android, Windows and macOS builds)

The Android APK, the Windows build and the macOS app ship a prebuilt **libmpv** shared library
(`libmpv.so` / `libmpv-2.dll`) that contains **mpv** and **FFmpeg**. Both
builds include every FFmpeg decoder, so Blu-ray (PGS) subtitles play.

| Platform | Source build | mpv | FFmpeg |
|---|---|---|---|
| Android (all ABIs) | [media-kit/libmpv-android-video-build v1.1.11](https://github.com/media-kit/libmpv-android-video-build/releases/tag/v1.1.11), `full` flavour ([flags](https://github.com/media-kit/libmpv-android-video-build/blob/main/buildscripts/flavors/full.sh)) | v0.36.0, `-Dgpl=false` → **LGPL-2.1-or-later** | `--disable-gpl --disable-nonfree --enable-version3` → **LGPL-3.0-or-later** |
| Windows x64 | [shinchiro/mpv-winbuild-cmake 20261210](https://github.com/shinchiro/mpv-winbuild-cmake/releases/tag/20261210) (`mpv-dev-x86_64-20261210-git-afd386480c.7z`, mirrored on this repository's `deps-libmpv-20261210` release because shinchiro deletes old builds) | v0.42.0 (git afd386480), GPL build → **GPL-2.0-or-later** | GPL build → **GPL-3.0-or-later** |
| macOS (universal) | [media-kit/libmpv-darwin-build v0.6.0](https://github.com/media-kit/libmpv-darwin-build/releases/tag/v0.6.0), `video-full` flavour | LGPL build → **LGPL-2.1-or-later** | LGPL build → **LGPL-3.0-or-later** |
| Linux | Not bundled. The `.deb` uses the distribution's `libmpv2`/`libmpv1` package. | distro package | distro package |

Notes:

- libmpv is a separate shared library. You can replace it with your own
  build: on Windows swap `libmpv-2.dll` next to the program; on Android
  rebuild the APK from this repository with a different libmpv.
- The Windows build is GPL. This app is GPL-3.0, so that is allowed; the
  app's own source is this repository.
- Complete corresponding source for these libraries is available from the
  build repositories linked above (their build scripts pin the exact upstream
  sources), and from upstream: <https://github.com/mpv-player/mpv>,
  <https://ffmpeg.org/download.html>.

Libraries linked into those libmpv builds (all GPL-3.0 compatible):

| Library | Licence | Android | Windows |
|---|---|---|---|
| libass | ISC | ✓ | ✓ |
| FreeType | FreeType License (FTL) | ✓ | ✓ |
| HarfBuzz | MIT | ✓ | ✓ |
| FriBidi | LGPL-2.1-or-later | ✓ | ✓ |
| dav1d | BSD-2-Clause | ✓ | ✓ |
| libxml2 | MIT | ✓ | ✓ |
| Mbed TLS | Apache-2.0 | ✓ | |
| libwebp, libjxl, Speex, libmysofa | BSD | | ✓ |
| oneVPL / libvpl, libmfx | MIT | | ✓ |
| zimg | WTFPL | | ✓ |
| libsoxr | LGPL-2.1-or-later | | ✓ |
| libbs2b | MIT | | ✓ |
| shaderc | Apache-2.0 | | ✓ |
| Little CMS (lcms2) | MIT | | ✓ |
| uchardet | MPL-1.1 / GPL-2.0+ / LGPL-2.1+ (used under LGPL) | | ✓ |
| MuJS | ISC | | ✓ |
| ANGLE (OpenGL ES on Windows) | BSD-3-Clause | | ✓ |

The Windows column describes the earlier media-kit build. The shinchiro build
links a larger set of libraries; its exact list and their licences are in
that build repository's `packages/` folder.

## Dart / Flutter packages

| Package | Licence |
|---|---|
| Flutter SDK and engine | BSD-3-Clause |
| media_kit, media_kit_video, media_kit_libs_* | MIT |
| sqflite_common_ffi | BSD-2-Clause |
| sqlite3 (Dart), with bundled SQLite | MIT; SQLite is public domain |
| http, path, path_provider | BSD-3-Clause |

The app's **Settings → About → View licences** page lists every Dart package
with its full licence text.

## Font

**Noto Sans** (`assets/fonts/NotoSans-Regular.ttf`) is used to render
subtitles on Android. Copyright 2022 The Noto Project Authors. Licensed under
the SIL Open Font License 1.1 (`assets/fonts/OFL.txt`).

## Trademarks and content

"DhakaFlix" is the name of a third-party media server. This project is not
affiliated with or endorsed by its operators. The app contains no media
content. It only plays files that the user's own DhakaFlix server provides.
