# Changelog

## 3DTrack v1.0.1

- Replaced the neon disc artwork with a custom, flat 3 monogram in the HOME Menu icon, banner and player start screen
- Added a matching PNG wordmark and editable SVG logo

## 3DTrack v1.0.0

- First public release with a dedicated HOME Menu icon, banner, CIA title ID and settings directory
- Simplified player and navigation with rounded controls, dark/light themes, and playback options grouped in Settings
- Startup logo with a 3D effect, layered album art, original menu chime, and IsArias creator credit
- Timed lyrics appear shortly before their LRC timestamp, word by word; complete lyric lines wrap without truncation
- Reinitialize download and decoder threads whenever the player screen opens again
- Cancel stale stream requests when changing songs or leaving the player
- Recover from temporary network stalls and try an alternate stream client for tracks that fail to open
- Keep search, library, queue, radio and playback features available

Requires a 3DS with Luma3DS and dumped DSP firmware. Install `3DTrack.cia` with FBI or run `3DTrack.3dsx` from the Homebrew Launcher.
