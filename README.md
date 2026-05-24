# background

A single self-contained HTML file that runs full-screen on an idle laptop as a passive "museum display." Rotates every 30 seconds through four categories of content.

No build step, no dependencies, no API keys. Open `dashboard.html` in a browser.

## Categories

- **News** — random headline from BBC News RSS
- **Finance** — CNBC Markets, MarketWatch, CNBC Business, Yahoo Finance (first that responds)
- **Wikipedia** — random article, two-column reader-style layout
- **Tech** — Hacker News top story with top comments, replies, and an article excerpt

## Features

- Per-category visual identity (accent color, headline size, layout variant)
- Article excerpt extraction chain: Mozilla Readability → Jina AI Reader → `og:description`
- Bot-wall detection so Cloudflare interstitials don't leak into excerpts
- Persistent "✕ Hide" button bans the current article per category (localStorage, with TTL — 24h for feeds, 90d for Wikipedia)
- Per-category ring buffer so the same article doesn't repeat in a session
- Manual `Next →` button (instant — never blocks on fetch)
- Clickable headlines open the source in a new tab
- Errors skip immediately to the next category instead of parking on a failure screen
- CORS proxies raced in parallel (`allorigins` vs `corsproxy.io`)
- Clock + date in 24h format, progress bar per rotation
- Graceful fade transitions between rotations

## Usage

```
open dashboard.html
```

That's it. `file://` works — no local server needed. For a real kiosk setup, point a browser at the file in full-screen mode (F11 on most browsers, Cmd+Ctrl+F on macOS) and leave it.

## Configuration

Edit the constants near the top of the `<script>` block:

- `ROTATION_MS` — how long each item stays on screen (default 30s)
- `FADE_MS` — fade transition duration (default 850ms)
- `CATS` — categories list; remove/reorder to change the rotation
- `BAN_TTL` — how long banned articles stay banned, per category

## Why

KVM-switched laptop sitting idle most of the day. Plain wallpaper felt wasted; a ticker feels noisy. This is the middle ground — calm, large editorial typography, glanceable but readable if you actually look at it.
