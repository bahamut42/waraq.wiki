# Multi-Monitor Setup

Waraq treats every connected display as its own independent
wallpaper canvas. This page covers how the multi-monitor system
works and how to configure it.

## How it works

When Waraq launches, it enumerates all connected displays via
CoreGraphics and creates a separate borderless window for each
one. Every window plays its own wallpaper independently.

Each display has its own:

- Wallpaper assignment
- Fit mode (stretch, fill, fit, tile)
- Mute setting (mute or unmute audio per display)
- Volume slider (when not muted)
- Enabled flag (you can disable Waraq on specific displays)

## Hardware ID profiling

Waraq saves display configurations by hardware ID, not display
index. This means:

- Unplugging one display does not blow away the others
- Plugging a previously-used display back in restores its last
  config automatically
- macOS reordering displays in System Settings does not affect
  Waraq's per-display state

## The Displays tab

Settings > Displays shows a row per connected display. Each row
includes:

- Display name and resolution
- A toggle to enable Waraq on that display
- A "Configure" button that opens the per-display settings
- A thumbnail of the currently-assigned wallpaper

## Show Numbers feature

Click "Show Numbers" in the Displays tab to flash a large
identifier on each physical screen. This makes it easy to match
the Displays-tab rows to the actual monitors on your desk -
useful when you have several similar displays.

## Waraq Primary

By default, Waraq treats whichever display macOS considers the
main display as its primary. You can override this with the
"Waraq Primary" selector to designate a different display as
primary. This affects:

- Which display shows the onboarding wizard
- Which display the Settings window opens on by default

This is independent of which display macOS treats as the system
main display.

## Configuring a display

1. Open Settings (Cmd+Comma)
2. Go to Displays
3. Find the row for the display you want
4. Click Configure
5. In the configure panel:
   - Choose a wallpaper from your Library
   - Set fit mode (Fill is usually best for varied aspect ratios)
   - Choose mute or unmute
   - Adjust volume if unmuted
6. Click Done

The change applies immediately.

## See also

- [[Performance Tuning]] - per-display performance settings
- [[Troubleshooting]] - if a display is not behaving as expected
