# Privacy

Waraq has a strict no-data-collection policy. This page documents
exactly what that means and what network activity to expect.

## What Waraq does not do

- Telemetry: none
- Analytics: none
- Crash reporting via third-party services: none
- Anonymous usage statistics: none
- Phone-home checks: none
- Marketing tracking: none
- Background sync to remote servers: none

There is no opt-in dialog asking to send "anonymous data" because
that feature does not exist.

## What Waraq does on the network

Waraq makes outbound network requests in exactly two scenarios:

### 1. Gallery API searches

When you type a query in Settings > Gallery > Pixabay/Pexels/NASA
and click Search, Waraq sends an HTTPS request to that API host
with your search query. The request includes:

- Your search text
- Your API key (Pixabay and Pexels only - NASA needs none)
- Standard HTTP headers (User-Agent identifying as Waraq, no
  unique identifiers)

The response is search results that get rendered as thumbnails.

### 2. Wallpaper downloads

When you click "Add to Library" on a Gallery result, Waraq
downloads that specific file via HTTPS from the source API's CDN.
Same headers as above, no extra metadata sent.

That is the complete list. If you never use the Gallery feature,
Waraq makes zero outbound connections.

## Where data lives

API keys you enter:

- Stored in your local UserDefaults (`~/Library/Preferences/com.bahamut.waraq.plist`)
- Never transmitted anywhere except to the API they belong to,
  for authentication
- Not synced via iCloud
- Not encrypted (UserDefaults is not designed for secrets - if
  this matters to you, use throwaway API keys or revoke them
  when you stop using Waraq)

Wallpaper files:

- Stored in `~/Library/Application Support/Waraq/`
- Never transmitted anywhere
- Not synced via iCloud

App settings (display profiles, performance preferences, etc):

- Stored in UserDefaults
- Local only

## What about the Browse Web tab?

Browse Web is a list of links. Clicking a tile opens the
external site in your default browser. Waraq does not fetch
content from those sites or proxy any traffic. The web request
is between your browser and the site, with the browser's normal
privacy settings.

## Verifying this yourself

Open Activity Monitor > Network tab. Launch Waraq, leave Settings
closed. The "Sent Bytes" and "Received Bytes" columns for the
Waraq process should stay at zero (or near-zero for OS-level
keepalives outside Waraq's control).

Use the Gallery actively and you will see network activity. Stop
using it and activity returns to zero.

If you observe Waraq making unexpected network requests, that is
a bug. File it at
[github.com/bahamut42/waraq/issues](https://github.com/bahamut42/waraq/issues).

## Open source means verifiable

Waraq's source code is at
[github.com/bahamut42/waraq](https://github.com/bahamut42/waraq).
Every network call lives in the open. Search the codebase for
`URLRequest`, `URLSession`, or specific API hosts to audit
exactly what Waraq does.
