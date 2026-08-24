# Third-Party APIs

External services the Neuro Karaoke clients depend on. None of these are operated by
NeuroKaraoke — their own docs and terms apply.

---

## Discord OAuth2

Identity provider for the primary sign-in flow.

| Endpoint | Purpose |
|---|---|
| `GET https://discord.com/oauth2/authorize` | Authorization page |
| `POST https://discord.com/api/oauth2/token` | Code → access token (PKCE, no client secret) |
| `GET https://discord.com/api/users/@me` | Profile: `id`, `username`, `global_name`, `discriminator`, `avatar` |

Scope requested is `identify` only. The Discord token is then traded for a NeuroKaraoke JWT via
[`POST /api/auth/discord-token`](Authentication#3-discord-token-exchange) — the Discord token is
**not** accepted by the NeuroKaraoke API directly.

Avatar URLs are built from the profile response:

```
https://cdn.discordapp.com/avatars/{userId}/{avatarHash}.png
```

The hash is also carried in the JWT as the `urn:discord:avatar` claim, so a signed-in client can
render an avatar without calling Discord again.

📖 [Discord OAuth2 docs](https://discord.com/developers/docs/topics/oauth2)

---

## LRCLIB

Community lyrics database, used as the fallback when
[`/api/songs/{id}/lyrics`](Lyrics#first-party-synced-lyrics) has nothing.

| Endpoint | Purpose |
|---|---|
| `GET https://lrclib.net/api/get?track_name=&artist_name=` | Exact match; `404` when there is none |
| `GET https://lrclib.net/api/search?q=` | Fuzzy search, returns an array |

Free and unauthenticated, but **send a descriptive `User-Agent`** identifying your app and a
contact URL — LRCLIB asks for this.

Full details on [Lyrics](Lyrics#lrclib-fallback).

📖 [lrclib.net](https://lrclib.net/docs)

---

## GitHub Releases

In-app update checking for the sideloaded Android and desktop builds.

**`GET https://api.github.com/repos/{owner}/{repo}/releases`**

```http
Accept: application/vnd.github+json
User-Agent: NeuroKaraoke-Android
```

> GitHub **requires** a `User-Agent`. Requests without one are rejected.

### Fields the clients read

| Field | Use |
|---|---|
| `tag_name` | Version, compared after stripping a leading `v`/`V` |
| `name` | Release title |
| `body` | Changelog markdown |
| `html_url` | Fallback link when no matching asset exists |
| `published_at` | ISO 8601 timestamp |
| `prerelease` | Beta flag |
| `assets[].name` | Matched by extension: `.apk`, `.exe`, `.dmg` |
| `assets[].browser_download_url` | Direct download |
| `assets[].size` | Bytes, for a progress bar |

The clients take `releases[0]` — the newest, **including prereleases** — rather than calling
`/releases/latest`, which skips them.

Unauthenticated GitHub API calls are rate-limited to 60/hour per IP. Cache the result.

📖 [GitHub Releases API](https://docs.github.com/en/rest/releases/releases)

---

## Bunny Stream

Video hosting for [videos and quote clips](Videos-and-Quotes).

| Pattern | Purpose |
|---|---|
| `https://vz-{zone}.b-cdn.net/{guid}/playlist.m3u8` | HLS manifest — **use this** |
| `https://vz-{zone}.b-cdn.net/{guid}/thumbnail.jpg` | Poster image |
| `https://vz-{zone}.b-cdn.net/{guid}/play.mp4` | Progressive MP4 — **frequently 404s** |
| `https://player.mediadelivery.net/embed/{guid}?autoplay=false` | Hosted iframe player |

The `url` field returned by the API often points at a stale `play.mp4`. Derive the HLS manifest
from `thumbnailUrl` instead — see [Videos & Quotes](Videos-and-Quotes#playing-a-video).

Zone IDs seen in responses: `vz-26de8a11-dde`, `vz-577614`.

---

## Cloudflare Images

Delivery CDN for cover art, gallery images, and badges.

```
https://images.neurokaraoke.com/WxURxyML82UkE7gY-PiBKw/{imageId}/{variant}
```

Also appears in the alternate `cdn-cgi` form, which [soundbites](Soundbites) return
pre-assembled:

```
https://neurokaraoke.com/cdn-cgi/imagedelivery/WxURxyML82UkE7gY-PiBKw/{imageId}/{variant}
```

Variants observed: `public`, `thumbnail`, `quality=80`, `512x512`.

> Every delivery is billed to the site operator. Prefer `thumbnail` in lists and do not
> prefetch. See the [gallery cost warning](Media-Gallery).

Resolution rules: [Common Patterns](Common-Patterns#cloudflare-images).

---

## AzuraCast

Self-hosted radio automation at `radio.twinskaraoke.com`, station shortcode `neuro_21`. Provides
the Icecast stream and the now-playing API used for the progress bar.

Covered in full on [Radio](Radio#azuracast-now-playing).

📖 [AzuraCast API docs](https://www.azuracast.com/docs/developers/apis/)
