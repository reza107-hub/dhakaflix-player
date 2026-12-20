# Changelog

## 1.1.4 – macOS

- New macOS app (one .dmg for Intel and Apple silicon Macs, macOS 10.15+).
  It is not notarised: the first time, right-click the app and choose Open.
  Picture subtitles (PGS and DVD) work on macOS too.

## 1.1.3 – Blu-ray subtitles on Android and Windows

- Blu-ray (PGS) picture subtitles now show on Android and Windows, for
  example in Swingers. 1.1.2 listed them in the menu, but the bundled video
  library had no decoder for them, so they stayed blank there (Linux was fine).
  Android now ships the `full` libmpv build and Windows the shinchiro libmpv
  build; both include every FFmpeg decoder.

## 1.1.2 – picture subtitles

- Picture subtitles now show. Many Blu-ray rips (for example Wild Tales,
  Swingers, Crazy, Stupid, Love and The Grand Budapest Hotel) only have PGS or
  DVD subtitles inside the file. These were hidden before; now they are listed
  in the subtitle menu with their language.

## 1.1.1 – smooth video on Linux

- Fixed video lag on Linux. Video is now drawn on the GPU instead of the CPU
  (CPU use for a 1080p HEVC file dropped from about 250% to normal).
- Linux: new "Open in mpv" button in the player. It plays the file in mpv from
  the same point, and your position is saved back when you close mpv.

## 1.1.0 – more servers

- Four DhakaFlix servers built in: DHAKA-FLIX-14, DHAKA-FLIX-7, DHAKA-FLIX-12
  and DHAKA-FLIX-10. Turn each on or off in Settings, or add your own.
- Search looks in all servers at once. Results appear as each server answers,
  show which server they are on, and can be filtered to one server. If a
  server does not answer, the others still show, with a note.
- Home lists the folders of each server. Continue watching works across all
  servers.
- Your watch history and resume positions from 1.0.0 are kept.
- Fixed a crash when leaving the player while the next episode was loading.

## 1.0.0 – first release

- Search DhakaFlix by name (folders and files), browse folders, episodes in
  natural order.
- Plays H.264, HEVC (including 10-bit), AC3, E-AC3 and DTS directly with
  hardware decoding when available. No transcoding.
- Audio track menu with language names; remembers your preferred language.
- Subtitles: embedded text tracks (SRT, ASS with styling) and matching
  `.srt` / `.ass` / `.vtt` files in the same folder. Size and delay controls.
- Versions menu to switch between 720p / 1080p / 2160p of the same title
  without losing your place.
- Resume where you stopped, Continue watching on the home screen, auto-play
  next episode with a 5-second countdown.
- Reconnects automatically after a network drop and continues from the same
  spot.
- Speed 0.5×–2×, double-tap to skip, landscape fullscreen on phones, keyboard
  shortcuts on desktop (Space, ←/→, ↑/↓, F, M, Esc).
- Everything stays on the device: no account, no analytics.
