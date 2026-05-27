# Performance Tuning

Waraq is designed to use minimal resources by default, but live
wallpapers do consume CPU, GPU, and battery. This page covers
how to dial things in.

## Default behavior

Waraq pauses automatically in these scenarios:

- A fullscreen app is in front of the wallpaper (you cannot see
  it anyway)
- The Mac is running on battery (configurable)
- Thermal pressure is high (the system is throttling)

When paused, Waraq drops CPU and GPU use to near zero.

## The Performance pane

Settings > Performance contains the global performance settings:

### Pause on battery

Pauses all wallpapers when the Mac is unplugged. On by default.
If you have a long-running laptop session and want wallpapers
to keep playing, turn this off.

### Frame rate cap

Limits the maximum frames per second Waraq renders. Default is
60. Lowering this to 30 cuts CPU and GPU use significantly with
minimal visible difference for most content.

### Render quality

Three levels:

- **High** - native resolution, best quality
- **Medium** - 75% resolution, lower memory footprint
- **Low** - 50% resolution, lowest impact, best for older Macs

### Memory limit per wallpaper

Caps how much memory any single wallpaper instance can use.
Lower values save RAM at the cost of more frequent texture
reloads. Default is reasonable for most setups.

## Per-display tuning

Settings > Displays > Configure (per display) lets you tune one
monitor without affecting the others:

- Disable Waraq on a specific display entirely
- Lower the fit-mode quality for non-primary displays
- Mute audio per display (default is muted)

For example: if your secondary monitor is just for documents and
chat, disable Waraq on it. Your primary display keeps the live
wallpaper, the secondary becomes a static black background, and
your CPU/GPU thank you.

## Monitoring

To check what Waraq is actually costing you, open Activity
Monitor and filter for "Waraq". Look at:

- % CPU column
- Memory column
- Energy Impact column (laptop only)

At idle (wallpapers paused), Waraq should show near-zero across
all three. Active playback varies with content complexity.

## When Waraq feels heavy

In order of impact:

1. **Lower frame rate cap to 30 fps** - biggest win for most users
2. **Drop to Medium render quality** - second biggest
3. **Disable Waraq on non-primary displays** - if you have more
   than one
4. **Use lower-resolution wallpapers** - a 4K wallpaper on a 1080p
   monitor is wasted decoding
5. **Switch to procedural wallpapers** - they are GPU-only and
   often lighter than video

## See also

- [[Multi-Monitor Setup]] - per-display tuning
- [[Troubleshooting]] - if performance is unexpectedly bad
