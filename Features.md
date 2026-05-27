# Features

Complete feature list for Waraq v1.0.0.

## Wallpaper playback

- Plays MP4, MOV, and M4V video files as live wallpapers
- Plays animated GIFs
- Six built-in procedural animations:
  - Aurora Borealis
  - Matrix Rain
  - Synthwave Drive
  - Starfield
  - Neural Network
  - Animated Gradient
- Procedural wallpapers are generated at runtime, so they take
  zero disk space
- Imports Wallpaper Engine `.we` video files (the video subset of
  the format - scene files with Lua scripting are not supported)
- Hardware video decoding when the codec supports it
- Configurable render quality and frame rate cap

## Multi-monitor support

- Each connected display gets its own wallpaper, fit mode, mute
  setting, and volume
- Profiles save by hardware ID, so swapping monitors does not
  break your setup
- Plugging a previously-used monitor back in restores its last
  configuration automatically
- "Show Numbers" feature flashes a large identifier on each
  physical screen so you can match Settings rows to displays
- Optional manual "Waraq Primary" selection, independent of which
  display macOS treats as main

See [[Multi-Monitor Setup]] for details.

## Built-in Gallery

Three free sources integrated:

- **Pixabay** - free stock footage with personal API key
- **Pexels** - free stock footage with personal API key
- **NASA Image and Video Library** - public domain, no key needed

Search results cache locally for 24 hours. One click adds a
downloaded wallpaper to your Library.

See [[Gallery Guide]] for setup and use.

## Browse Web

Curated list of community wallpaper sites:

- MotionBGs
- MoeWalls
- MyLiveWallpapers
- Wallsflow

Waraq links to these sites but does not scrape, proxy, or
redistribute their content. You download wallpapers manually
under each site's personal-use license, then drag the file onto
Waraq's Library tab to import.

See [[Wallpaper Sources]] for licensing details.

## Performance

- Pauses automatically behind fullscreen apps
- Pauses on battery (configurable)
- Pauses under thermal pressure
- Hardware decoding when available
- Configurable frame rate cap per profile
- Drops frames under heavy load instead of slowing the system
- Adjustable memory limit per wallpaper

See [[Performance Tuning]] for tweaking.

## Onboarding

- 5-step setup wizard on first launch
- Pick displays, choose a starter wallpaper, set performance
  preferences
- "Run Setup Again" available in the About pane any time

## Privacy

- Zero telemetry
- No analytics
- No phone-home
- No anonymous usage data
- The only outbound network requests Waraq ever makes are API
  calls to your chosen Gallery source when you actively search,
  and HTTP downloads of the specific wallpapers you choose to add

See [[Privacy]] for the full breakdown.
