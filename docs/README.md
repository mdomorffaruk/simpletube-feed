# SimpleTube Feed — Documentation

SimpleTube Feed displays your YouTube channel, playlist, and (in Pro) Shorts
feeds on WordPress — fast, clean, and free of the bloat of larger social-feed
plugins.

This documentation covers both **SimpleTube Feed Lite** (free) and
**SimpleTube Feed Pro** ($7 one-time).

---

## Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Shortcode usage](#shortcode-usage)
4. [Gutenberg usage](#gutenberg-usage)
5. [RSS mode](#rss-mode)
6. [API mode (Pro)](#api-mode-pro)
7. [Creating a YouTube API key](#creating-a-youtube-api-key)
8. [API quota](#api-quota)
9. [Caching](#caching)
10. [Troubleshooting](#troubleshooting)
11. [Common errors](#common-errors)
12. [Security & privacy](#security--privacy)
13. [Lite vs Pro](#lite-vs-pro)
14. [Upgrade instructions](#upgrade-instructions)
15. [Changelog](#changelog)

---

## Installation

### Lite (free)

1. Download `simpletube-feed-lite-1.0.0.zip` from the
   [product page](https://mdomorffaruk.github.io/simpletube-feed/).
2. In WordPress, go to **Plugins → Add New → Upload Plugin**.
3. Choose the ZIP file and click **Install Now**, then **Activate**.
   (Alternatively, extract the ZIP and upload the `simpletube-feed` folder to
   `wp-content/plugins/`.)

### Pro

The Pro ZIP (`simpletube-feed-pro-1.0.0.zip`) is delivered to you after
purchase. It **bundles both** `simpletube-feed` (Lite) and
`simpletube-feed-pro`, so installing the Pro ZIP brings everything along:

1. Install the Pro ZIP the same way (Plugins → Add New → Upload Plugin).
2. Activate **both** plugins (SimpleTube Feed Lite and SimpleTube Feed Pro).
3. Go to **Settings → SimpleTube Feed Pro** to create saved feeds.

**Requirements**

- WordPress 5.8+
- PHP 7.4+

---

## Configuration

### Lite — one channel feed

Go to **Settings → SimpleTube Feed**:

- **Channel ID** — the 24-character string from your channel URL
  (`youtube.com/channel/UCxxxxxxxxxxxxxxxxxxxxxx`).
- **Limit** — how many videos to show (default 6).
- **Layout** — grid or list.
- **Show title / date** — toggle card metadata.
- **Open in new tab** — control link behavior.
- **Cache duration** — how long to cache the feed (default 1 hour).
- **Clear cache** — force a refetch now.

### Pro — multiple feeds

Go to **Settings → SimpleTube Feed Pro** and click **Add feed**:

- **Feed name** — a unique slug you use in the shortcode (e.g. `my-videos`).
- **Type** — channel or playlist.
- **Channel ID / Playlist ID** — the identifier for that feed.
- **Layout** — grid, list, carousel, or featured.
- **Limit** — number of items.
- **Metadata** — show/hide title, description, channel name, date.
- **Custom CSS** — optional per-feed CSS.
- **API mode** — enable for Shorts (requires a YouTube Data API key).

You can then **import/export** all saved feeds as JSON.

---

## Shortcode usage

### Lite

```
[simpletube_feed channel="UCX_your_channel_ID" limit="6"]
```

Attributes:

| Attribute | Default | Description                         |
|-----------|---------|-------------------------------------|
| `channel` | (none)  | YouTube channel ID.                 |
| `limit`   | 6       | Number of videos to display.        |

If no `channel` is given, the plugin falls back to the channel ID set on the
Settings page.

### Pro

```
[simpletube_feed_pro feed="my-videos"]
```

Where `my-videos` is the name of a saved feed. Example:

```
[simpletube_feed_pro feed="my-videos" layout="carousel" limit="8"]
```

---

## Gutenberg usage

Both plugins register a **SimpleTube Feed** block in the block editor:

- Search for “SimpleTube” in the block inserter.
- Set the channel (Lite) or choose a saved feed (Pro).
- Configure layout, limit, and metadata in the block sidebar.

The block renders server-side, so every attribute is sanitized and output
escaped exactly like the shortcode.

---

## RSS mode

Lite (and Pro’s channel/playlist feeds) use **YouTube’s official public RSS
feed**:

```
https://www.youtube.com/feeds/videos.xml?channel_id=UCxxxxxxxxxxxxxxxxxxxxxx
```

- No API key required.
- No scraping — this is YouTube’s documented public feed.
- Feed data is parsed safely (XXE disabled) and cached with WordPress
  transients.

Playlists use the equivalent public playlist RSS. This is the default and
recommended mode for channels because it costs nothing and needs no quota.

---

## API mode (Pro)

Pro optionally uses the **YouTube Data API v3** for features that RSS cannot
provide reliably — notably **Shorts** feeds.

- API mode is **off by default**.
- You supply **your own** YouTube Data API key via **Settings → SimpleTube
  Feed Pro → API key**.
- Your key is stored in a WordPress option and **never** sent to any SimpleTube
  server.
- Responses are cached to minimize API quota usage.

---

## Creating a YouTube API key

1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create or select a project.
3. Go to **APIs & Services → Library** and enable the
   **YouTube Data API v3**.
4. Go to **APIs & Services → Credentials → Create credentials → API key**.
5. Copy the key into **Settings → SimpleTube Feed Pro → API key**.
6. **Restrict the key** (strongly recommended): under your key’s restrictions,
   restrict to the **YouTube Data API v3**, and (for a shared/self-hosted key)
   limit by HTTP referrer or IP to your site only.

> Only the API key itself is required. No OAuth consent screen or client
> credentials are needed for public feed reads.

---

## API quota

- The YouTube Data API v3 default quota is **10,000 units per day**.
- A `videos.list` / `search.list` call costs roughly **100 units** per request.
- Caching means the plugin only calls the API when the cache expires — for a
  typical site with a 1-hour cache, that is ~24 requests/day (~2,400 units),
  comfortably within quota even for several feeds.
- You can raise the cache duration in Settings to reduce calls further.

**What happens if quota is exhausted?** The plugin returns an API error, keeps
serving the last cached feed if one exists, and shows a clear error message in
the admin. It never breaks the page silently.

---

## Caching

Both plugins cache every fetched feed with WordPress **transients**:

- **Lite**: cache duration is set on the Settings page (default 1 hour).
- **Pro**: cache duration is configurable **per feed**.

Caching means the YouTube network request happens once per cache window, not on
every page load — keeping your site fast and your API quota low.

When you update your channel, use the **Clear cache** button in Settings to
refetch immediately.

---

## Troubleshooting

**“No channel ID configured.”**
Set the channel ID on **Settings → SimpleTube Feed** or pass `channel` in the
shortcode.

**The feed is empty or shows an error message.**
The plugin caches the last known-good feed. If a fetch fails (channel removed,
network error, API quota), it shows a graceful fallback. Use **Clear cache** to
retry.

**My channel ID is wrong.**
Channel IDs start with `UC` and are 24 characters. Double-check the URL:
`youtube.com/channel/UCxxxxxxxxxxxxxxxxxxxxxx`.

**Pro shortcode says “unknown feed.”**
The shortcode name must exactly match a saved feed name in **Settings →
SimpleTube Feed Pro**.

---

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `No channel ID configured` | missing channel | set it in Settings or shortcode |
| `Feed could not be fetched` | network / transient failure | clear cache and retry |
| `API key required for this feed` | Shorts without key | add API key in Pro settings |
| `API quota exceeded` | daily quota used | raise cache duration / wait until reset |

---

## Security & privacy

SimpleTube Feed is built like a security product, because it is one:

- **No analytics, no tracking, no cookies, no external accounts.**
- The plugin fetches YouTube’s public RSS **directly from your server** using
  WordPress’s HTTP API.
- **No data is sent to any SimpleTube server** at any time.
- API keys are stored in WordPress options and never exposed to the frontend
  JavaScript or transmitted to third parties.
- All output is **escaped**; all admin input is **sanitized**; privileged
  actions require the correct **capability + nonce**.
- Feed XML is parsed with **XXE disabled** and size limits.
- No arbitrary code execution, no unsafe AJAX, no global namespace pollution
  (namespaced / prefixed with `STF_` / `STFP_`).

See `security-review.md` in the plugin repository for the full audit.

---

## Lite vs Pro

| Feature | Lite (free) | Pro ($7 one-time) |
|---------|-------------|-------------------|
| Channel feed (public RSS) | ✅ | ✅ |
| Grid & list layouts | ✅ | ✅ |
| Shortcode | ✅ | ✅ |
| Gutenberg block | ✅ | ✅ |
| Basic settings page | ✅ | ✅ |
| Multiple saved feeds | — | ✅ |
| Playlist feeds | — | ✅ |
| Shorts (YouTube Data API) | — | ✅ |
| Carousel & featured layouts | — | ✅ |
| Per-card metadata controls | — | ✅ |
| Custom CSS per feed | — | ✅ |
| Import / export config | — | ✅ |
| Free lifetime updates | ✅ | ✅ |

Lite is a genuinely useful plugin on its own — no upsell wall, no artificial
limits. Pro adds real, meaningful functionality.

---

## Upgrade instructions

1. Purchase Pro from the [product page](https://mdomorffaruk.github.io/simpletube-feed/).
2. You receive the Pro ZIP by email.
3. Install the Pro ZIP (Plugins → Add New → Upload Plugin). It installs both
   Lite and Pro alongside each other; your existing Lite settings are kept.
4. Activate both plugins and create saved feeds under **Settings → SimpleTube
   Feed Pro**.

---

## Changelog

### 1.0.0 — Initial release

- Lite: channel RSS feed, grid/list layouts, shortcode, Gutenberg block,
  settings page, transient caching, graceful fallbacks.
- Pro: multiple feeds, playlists, Shorts via optional API, carousel & featured
  layouts, metadata controls, custom CSS, import/export.
- Security hardening and test suite throughout.
