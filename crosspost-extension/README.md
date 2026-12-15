# Twitter/X Crosspost Extension

A Chrome Extension (Manifest V3) to crosspost from Twitter/X to **Bluesky**, **Mastodon**, and **Threads** simultaneously.

> Based on the original userscript by [59de44955ebd](https://github.com/59de44955ebd/twitter-to-bsky) — Licensed under MIT.

---

## Features

- ✅ Crosspost to Bluesky, Mastodon, Threads in one click
- 🖼 Image support (up to 4 images) — via [catbox.moe](https://catbox.moe) for Threads (no account required)
- 🎠 Carousel post for 2–4 images on Threads
- 🔗 YouTube card embed for Bluesky (title + channel name via oEmbed)
- ⌨️ Keyboard shortcut: `Ctrl+Enter` / `Alt+Enter`
- 🔑 Threads token expiry management with one-click refresh
- 👁 Per-service visibility toggle (hide services you don't use)
- ⚡ Parallel posting to all platforms simultaneously
- 🔄 Auto-reload Twitter tab after saving settings

---

## Installation

1. Download or clone this repository
2. Open Chrome → `chrome://extensions/`
3. Enable **Developer mode** (top right)
4. Click **Load unpacked** → select the `chrome-extension` folder
5. Click the extension icon and configure each service

---

## Setup

### 🦋 Bluesky
- Go to [bsky.social](https://bsky.social) → Settings → Privacy and Security → **App passwords**
- Create a new App Password and enter it in the extension settings

### 🐘 Mastodon
- Go to your instance → Settings → Development → **New Application**
- Copy the Access Token and enter it in the extension settings

### 🧵 Threads
1. Create an app at [Meta for Developers](https://developers.facebook.com/) and add the **Threads API** product
2. Install the companion Chrome extension **Threadsトークン 取トーくん** ([GitHub](https://github.com/KinaPPP/threads-token-tool) / [guide page](https://kinappp.github.io/threads-token-tool/)). It performs authorization and exchanges the short-lived token for a long-lived one (valid for 60 days) inside the extension — no relay server is used.
3. In the Meta app's Threads API settings, paste the **redirect URL shown in 取トーくん** into **「有効なOAuthリダイレクトURI」**, then **click the suggestion that appears below the field to confirm it (just pasting is not enough) and press 「変更を保存」**. Otherwise Meta returns an error during authorization. The uninstall / delete callback URL fields may stay empty for personal use unless Meta asks for them.
4. Enter the **Threads App ID** and **App Secret** in 取トーくん and press 「Threadsと連携してトークンを取得する」. Copy the long-lived token — the tool does not store it.
5. Get your User ID:
   ```
   GET https://graph.threads.net/v1.0/me?access_token=YOUR_TOKEN
   ```
6. Enter the token and User ID in this extension's settings
7. Use the **「更新」(Refresh)** button before the token expires

### 📦 Image uploader (for Threads image posts)
No setup required. Threads API requires a public image URL — this extension handles that automatically using one of the following methods:

| Condition | Method |
|-----------|--------|
| Bluesky is configured | **Bluesky CDN** is used as relay — no external service needed |
| Bluesky is not configured | **catbox.moe** or **litterbox** is used as relay |

**Why Bluesky CDN?** When you upload an image to Bluesky, it gets a permanent public URL on `cdn.bsky.app`. This extension reuses that URL to pass to the Threads API, eliminating dependency on third-party uploaders entirely.

> **Note:** If you only use Mastodon or Threads (without Bluesky), catbox.moe / litterbox is still required. This is because the Bluesky CDN relay only works when Bluesky credentials are configured.

Once Threads fetches the image, it's stored on Meta's CDN — the relay URL is only needed at the moment of posting.

---

## How it works

```
Twitter/X post
    ↓ Click tweet button (crosspost checkboxes checked)
    ├── Bluesky  — direct blob upload via API
    ├── Mastodon — direct blob upload via API
    └── Threads  — image relay → Threads API
                   ├── Bluesky configured: blob → Bluesky CDN (cdn.bsky.app) → Threads API
                   └── Bluesky not configured: blob → catbox.moe → Threads API
```

All three platforms are posted in **parallel** for maximum speed.

---

## Checkbox behavior after posting

| Result | Behavior |
|--------|----------|
| All success | Checkboxes reset to default settings |
| Twitter-only post (all OFF) | Checkboxes reset to default settings (reply boxes are not reset) |
| Partial failure | Failed platforms stay checked (easy retry), succeeded platforms unchecked |

---

## Known limitations

- **Threads ignores blank lines.** Threads does not display empty lines (blank-line gaps between paragraphs), even for posts made in the Threads app itself, so crossposted text appears as consecutive lines there. This is Threads' own behavior and cannot be changed from the extension.
- **Twitter/X collapses multiple blank lines into one**, so the extension does the same (2+ blank lines become one) to keep Bluesky/Threads/Mastodon looking like the original tweet.
- Reply composers (the reply dialog and the inline reply box on a post's page) start with the crosspost checkboxes OFF. Turn them on manually if you want a reply to be crossposted as a standalone post.

## Version history

| Version | Changes |
|---------|---------|
| v0.28.5 | Fix: images posted to Bluesky showed gray bars above/below (or beside) because no aspectRatio was sent. The width/height of the uploaded image is now measured and sent. |
| v0.28.4 | Fix: the v0.28.3 reset never ran (with all checkboxes OFF the click bypasses the crosspost code). The checkboxes are now restored to defaults right at the click/Ctrl+Enter (reply boxes excluded). |
| v0.28.3 | Fix: after a Twitter-only post (all checkboxes OFF), the checkboxes now return to the default settings (reply boxes excluded). |
| v0.28.2 | Reply composers shown inline on a post's page (new UI) now start with the crosspost checkboxes OFF, like the reply dialog (detected by the reply placeholder). |
| v0.28.1 | Fix: after crossposting, the checkbox was restored but its pill color was not updated (now fires a change event). |
| v0.28.0 | Support the redesigned Twitter/X UI (Dec 2026: data-testid removed; composer is now a <form> + <textarea>) while keeping the old UI working. New DOM adapter layer for post button, composer root, text, images, link card, reply mode and quote tweets (quote_tweet_id in URL). |
| v0.27.9 | Fix: URL of a cancelled quote (quote preview removed from the composer) was still appended to the next unrelated crosspost. The saved quote URL is now discarded unless the quoted tweet's preview is still shown in the composer. |
| v0.27.8 | Revert the Threads-only newline tweak from v0.27.7 (no effect). Threads ignores blank lines by design, even for posts made in the Threads app. |
| v0.27.7 | Threads: blank lines were displayed one newline short (blank line disappeared), so one extra newline is added to blank-line runs when sending to Threads. |
| v0.27.6 | Match Twitter's posted result for blank lines: read the draft per Draft.js block, then collapse runs of 2+ blank lines into one (Twitter itself does this on posting), so Bluesky/Threads/Mastodon look the same as the tweet. |
| v0.27.5 | Read the draft text per Draft.js block (textContent) instead of innerText, so blank lines are posted exactly as typed (v0.27.3 collapsed intentional double blank lines). Falls back to innerText if no blocks are found. |
| v0.27.4 | Remove debug logs; add Threads token tool (取トーくん) setup guide to README. |
| v0.27.3 | Fix doubled blank lines on Bluesky: Twitter's editor returns 3 newlines per blank line, so runs of 3+ newlines are collapsed to one blank line. |
| v0.27.2 | Bluesky hashtag facets (#tag now linked). |
| v0.27.1 | Fix Bluesky App Password link URL (bsky.social → bsky.app). |
| v0.27.0 | Cache Bluesky auth token in chrome.storage.local (2-hour reuse, refreshSession on expiry, createSession only when necessary). Auto-invalidate cache on app password change. Prevents RateLimitExceeded on createSession endpoint. |
| v0.26.1 | Fix Twitter card thumbnail fetch (pbs.twimg.com requires Cookie — switched to direct fetch() in content script). Fix Twitter card detection (replaced ancestor traversal with direct querySelectorAll + compareDocumentPosition). |
| v0.26.0 | Internal refactor: Bluesky CDN relay for Threads is now only used when Bluesky is also being posted to (eliminates orphan blob uploads). Bsky+Threads dual posts now share a single blob upload and authentication. Threads-only posts always use catbox.moe / litterbox. No user-facing setting changes. |
| v0.25.0 | Append quoted tweet URL to crosspost text on quote-RT; popup version badge now dynamically loaded from manifest.json |
| v0.24.7 | Extend auto-retry to TEXT and IMAGE single container creation (was carousel child only) |
| v0.24.6 | Add single auto-retry (3s delay) for Threads carousel child container creation on unexpected server error |
| v0.24.5 | Fix crash when fetchOgp returns null title (decode() called on null) |
| v0.24.4 | Improve fetchOgp: binary fetch with charset auto-detection (Shift-JIS, EUC-JP, etc.) and relative og:image URL resolution; fixes thumbnail missing on sites like dアニメストア |
| v0.24.3 | Add Spotify oEmbed support for Bluesky link cards (artist/album/track/playlist); falls back to OGP on failure |
| v0.24.2 | Simplify processing toast to single "クロスポスト中…" message; demote "checkboxes injected" log to console.debug |
| v0.24.1 | Processing toast stays visible throughout crosspost (spinner + step-by-step messages); auto-replaced by success/error on completion |
| v0.24.0 | Use Bluesky CDN (cdn.bsky.app) as Threads image relay when Bluesky is configured — eliminates catbox.moe dependency for Bluesky users; catbox remains as fallback when Bluesky is not configured |
| v0.23.3 | Fix 4-image carousel timeout: extend bgFetch timeout 90s→180s; add extra polling intervals for CAROUSEL container (max 59s vs 29s for others) |
| v0.23.2 | Fix hang: wrap execCrosspost in try/finally to guarantee is_processing reset on any error (e.g. bgFetch port closed during carousel polling) |
| v0.23.1 | Fix image upload CORS error: catbox.moe / litterbox changed CORS policy; route uploads through background.js instead of direct fetch |
| v0.23.0 | Keyboard shortcuts Alt+0〜3 for checkbox toggle (Alt+0=all, Alt+1=Bsky, Alt+2=Threads, Alt+3=Mastodon); option to disable Alt shortcuts for conflicting environments; settings panel reordered (Bluesky→Threads→Mastodon); popup width expanded to 500px |
| v0.22.15 | Fix critical crosspost bug (v0.22.11 regression): restore v0.22.6 dialog-only isReplyMode; home screen false positive was skipping crosspost entirely |
| v0.22.11 | Auto-uncheck checkboxes in reply dialog (dialog-only) |
| v0.22.6 | Upload images to catbox directly from content.js (bypass bgFetch port issue) |
| v0.22 | Service Worker keep-alive port sharing for long crosspost sessions |
| v0.21 | Service Worker keep-alive (PING every 20s to prevent SW sleep during upload) |
| v0.20 | Auto-uncheck crosspost boxes in reply mode (placeholder + DOM detection, JP/EN) |
| v0.19 | Grey light theme for settings popup, add homepage_url to manifest |
| v0.18 | OGP card embed for general URLs on Bluesky (title, description, thumbnail) |
| v0.17 | Progressive image compression for Bluesky (auto-resize until under 976KB) |
| v0.16 | Uploader selector (catbox.moe / litterbox), restrict host_permissions, fix description version |
| v0.15 | Wider popup (420px) and larger font sizes for readability |
| v0.14 | Auto-reload Twitter tab after saving settings |
| v0.13 | Dedicated crosspost bar below Twitter toolbar (Plan A UI) |
| v0.12 | Per-service visibility toggle in settings |
| v0.11 | YouTube oEmbed for Bluesky card description |
| v0.10 | First stable release as Chrome Extension |

> **既知の仕様:** バルーンアイコンから開く返信ダイアログではチェックボックスが自動OFFになります。返信をキャンセルしてホーム画面に戻った場合はOFFのままになります。再度マルチポストする場合は手動でONにしてください。

---

## License

MIT License — see [LICENSE](LICENSE)

Original work: Copyright (c) 59de44955ebd  
Modifications: Copyright (c) 2026 KinaPPP
