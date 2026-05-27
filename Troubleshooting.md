# Troubleshooting

Common issues and how to fix them.

## Installation issues

### "Waraq is damaged and cannot be opened"

This should not happen because Waraq is notarized by Apple. If
it does, your Mac may have very strict Gatekeeper settings.

Fix: open System Settings > Privacy and Security, scroll to the
bottom, click "Open Anyway" next to the Waraq warning.

### "Waraq can't be opened because it is from an unidentified developer"

Same fix as above. Waraq IS signed and notarized, this can show
up if the file got corrupted during download. Re-download from
the [latest release](https://github.com/bahamut42/waraq/releases/latest).

### The DMG won't mount

Re-download the DMG. Sometimes downloads truncate. The file size
should match what is listed on the release page.

## Runtime issues

### I don't see the menu bar icon

macOS hides menu bar icons when the bar is crowded. Look for a
small chevron or "..." in your menu bar - clicking it reveals
hidden items.

If you use a menu bar manager like Hidden Bar or Bartender, check
its settings.

### Waraq launches but no wallpaper appears

Open Settings (Cmd+Comma) > Displays. Check that:

1. The display you want has its toggle ON
2. A wallpaper is assigned (click Configure to see)
3. You are not on battery with "Pause on battery" enabled (see
   Performance tab)
4. No fullscreen app is in front - wallpapers pause behind
   fullscreen apps by design

### Wallpaper plays for a few seconds then stops

This usually means thermal pressure or another auto-pause
trigger. Check the Activity Monitor for high temperatures.
Lower the frame rate cap in Performance settings.

### Wallpaper looks pixelated

The source file resolution is lower than your display's. Use 4K
source files for 4K displays. Gallery sources (Pixabay, Pexels,
NASA) usually offer HD or 4K downloads.

### Audio plays even though I want silence

Each display has its own mute setting. Open Settings > Displays
> Configure on the display playing audio, toggle Mute. Default
is muted.

## Multi-monitor issues

### Display order looks wrong

Click "Show Numbers" in the Displays tab. macOS and Waraq order
displays independently; Show Numbers helps you match them.

### Profile lost when monitor unplugged

Should not happen. Waraq saves by hardware ID. If a specific
monitor's profile vanished, file a bug with the monitor model
and macOS version.

## Performance issues

### Waraq uses too much CPU

Open Performance settings:

1. Lower frame rate cap to 30 fps
2. Drop render quality to Medium
3. Disable Waraq on non-primary displays
4. Switch to a procedural wallpaper instead of video

### Battery drains faster with Waraq running

Make sure "Pause on battery" is enabled in Performance. If it is
and you are still seeing high drain, try a lower frame rate cap
or disable Waraq on secondary displays.

## Gallery issues

### Search returns nothing

Make sure your API key is set for Pixabay and Pexels (Settings >
Gallery > each source). NASA does not need a key.

If you have keys set and search still fails, the API may be
rate-limited or temporarily down. Try again in a few minutes.

### Downloaded wallpaper does not appear in Library

Go to Library tab and click Refresh. Sometimes the index does
not update immediately after a Gallery add.

## Still stuck

File a bug at
[github.com/bahamut42/waraq/issues](https://github.com/bahamut42/waraq/issues).
Include:

- macOS version (Apple menu > About This Mac)
- Mac model (same place)
- Waraq version (Settings > About)
- Steps to reproduce
- Screenshots if relevant

## See also

- [[FAQ]] - common questions answered
- [[Performance Tuning]] - if performance is the issue
