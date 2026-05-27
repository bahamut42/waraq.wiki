# FAQ

## Is Waraq free?

Yes. Forever. GPL v3 ensures it stays free.

## Does Waraq track me?

No. Zero telemetry, zero analytics, zero phone-home. See
[[Privacy]] for the full breakdown.

## Does Waraq need an internet connection?

Only when you actively use the Gallery to search and download
wallpapers. Once a wallpaper is in your Library, no internet is
needed to play it.

## Why is the Gallery not showing results?

Pixabay and Pexels require free API keys. If you have not added
yours, the search will fail. See [[Gallery Guide]] for setup.

NASA does not need a key but its API can be slow. Try again if
the first search times out.

## Can I use my own video files?

Yes. Drop any MP4, MOV, M4V, or GIF file into Settings > Library.

## What about Wallpaper Engine files?

Waraq imports the video subset of `.we` files. Scene files (with
Lua scripts) are not supported.

## Why does Waraq use more CPU on my Mac than Apple's screensaver?

Apple's screensaver uses tightly-optimized private frameworks and
plays at a low frame rate. Waraq uses public AVPlayerLayer APIs
at up to 60 fps. Lower the frame rate cap to 30 in Performance
settings to close the gap.

## Can I use Waraq on macOS 13 or older?

No. Waraq requires macOS 14 Sonoma or later because it uses
APIs added in that release.

## How do I uninstall Waraq?

Quit Waraq via the menu bar icon. Drag `/Applications/Waraq.app`
to Trash. Empty Trash. Optionally remove
`~/Library/Application Support/Waraq/` to clean up app data.

No hidden uninstaller, no leftover daemons, no system extensions.

## Can I run Waraq at login?

Yes. Settings > General > Launch at login.

## Does Waraq work on external monitors?

Yes. See [[Multi-Monitor Setup]] for per-display configuration.

## Can I contribute?

Yes please. See [[Contributing]].

## Where is the project hosted?

[github.com/bahamut42/waraq](https://github.com/bahamut42/waraq).
File bugs at [github.com/bahamut42/waraq/issues](https://github.com/bahamut42/waraq/issues).

## Will Waraq be on the Mac App Store?

Probably not. GPL v3 is incompatible with the Mac App Store's
terms, and Waraq's wallpaper mechanism requires AppKit access
that the App Store sandbox forbids. See [[Roadmap]] for what is
planned instead.

## Why is the app called Waraq?

Arabic for paper (ورق). I'm Saudi, the project is mine, and naming
your desktop wallpaper app "paper" in your own language was too
good to pass up.
