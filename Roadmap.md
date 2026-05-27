# Roadmap

What is planned for Waraq after v1.0.0 and what is being
considered. No commitments on dates. Open source schedules are
unpredictable, and Waraq is built in spare time.

## Confirmed (post-v1.0.0)

These items have been scoped and are next up in priority order.

### 1. Configurable library location with external drive support

The top user request. Today, Waraq stores wallpapers at
`~/Library/Application Support/Waraq/`, which is hardcoded.
This is a problem for users with large libraries who want to
keep them on an external SSD.

The plan: use security-scoped bookmarks so users can pick any
location (internal or external) and Waraq retains access across
restarts. Will support multiple library locations and a default
selection.

### 2. Sparkle auto-update framework

Today, updating Waraq means manually downloading the latest
release. Adding [Sparkle](https://sparkle-project.org) gives
in-app update notifications and one-click upgrades.

### 3. Homebrew Cask installation

For macOS users who manage their software via Homebrew, install
will become `brew install --cask waraq`. Submission to the
Homebrew Cask repo is a one-time setup.

### 4. Motion previews in the in-app Gallery

Today, Gallery thumbnails are static. The wallpaper plays as
motion video on the desktop, but the in-app preview is a still.
Switching previews to AVPlayerLayer (the same pipeline used for
desktop playback) gives a much better preview experience.

### 5. Additional built-in procedural wallpapers

Six is a good start. More is better. New procedural options give
users zero-disk-space, zero-network alternatives.

## Exploring (next wave of substantial features)

These are bigger features that would meaningfully expand what
Waraq can do.

### Audio-reactive wallpapers

Wallpapers that respond to system audio in real time - bars
pulsing to music, waves rolling with the beat, color shifts
following the soundtrack. This is one of the signature
distinguishing features of premium wallpaper apps on other
platforms. Implementation needs system audio tap (requires user
permission) and frequency analysis via Accelerate.framework.

### Time-of-day and scheduled wallpaper switching

Automatically swap wallpapers based on time of day, sunrise/sunset,
or a user-defined schedule. macOS already does this for static
images via Dynamic Wallpapers; bringing the same idea to live
wallpapers means a different aesthetic in the morning vs. late
at night, or for different focus contexts.

### Wallpaper playlists with auto-rotation

User-defined playlists of wallpapers that rotate on a schedule
(every N minutes, hours, or days). Stops the desktop from
feeling static when you settle on one wallpaper for too long.
Combined with the previous feature, you could have a "morning"
playlist and an "evening" playlist.

### Focus Mode and Shortcuts integration

Different wallpapers for different macOS Focus modes (Work,
Sleep, Personal). Expose Waraq actions (pause, resume, switch
wallpaper, switch profile) via the Shortcuts app so they can be
triggered by other automations or globally hotkeyed.

### Metal shader-based wallpapers

Support for GLSL-style or Metal-native shader code as wallpaper
content. Shaders give you infinite procedural variation at
near-zero file size and very low CPU. Aesthetic options that
video and procedural Swift code cannot match. Likely needs a
shader gallery and a simple way for users to import community
shaders.

### Multi-language support starting with Arabic

Today, Waraq's UI is English only. Localization for Arabic
(RTL-aware), and other languages over time, broadens who can
use the app comfortably. Waraq's name and brand are Arabic
already - the UI should follow.

## Considering (smaller items, community input welcome)

These are smaller or more speculative ideas.

- Window-aware effects (subtle blur or parallax where there is a
  window above the wallpaper)
- iCloud sync of wallpaper library across multiple Macs
- Quick Look integration so you can preview wallpaper files in
  Finder
- Menu bar mini-visualization of the current wallpaper state
- Wallpaper history and favorites for fast switching
- Per-app wallpapers (when X app is focused, show Y wallpaper)
- Recording mode (capture desktop sessions including the live
  wallpaper for content creation)
- More Gallery sources (subject to API stability and licensing)

If something here matters to you, open a
[Discussion](https://github.com/bahamut42/waraq/discussions) or
add a +1 to an existing issue. User signal moves things up the
priority list.

## What is NOT planned

These have been considered and rejected, for reasons documented
where relevant.

### Mac App Store distribution

GPL v3 is incompatible with the Mac App Store's terms (Apple's
DRM clause vs. GPL's no-additional-restrictions clause).
Additionally, the wallpaper mechanism Waraq uses requires AppKit
access that the App Store sandbox forbids.

Even if these were solved, App Store would require maintaining a
parallel codebase with reduced features. Not worth it. GitHub +
Sparkle + Homebrew gives macOS users 95% of what App Store
distribution would provide, without the constraints.

### Paid tiers, in-app purchases, donations-as-features

Waraq stays free, GPL v3, in full. No "Pro" version. No locked
features. The PayPal link is a "throw something my way if you
want" gesture, never a gate.

### Telemetry, analytics, crash reporting

Permanently rejected. See [[Privacy]] for why.

## See also

- [[Contributing]] - help build the next feature
- [[FAQ]] - questions about scope, App Store, etc.
