# Neuro Karaoke API Documentation

Unofficial reference for the HTTP APIs behind [neurokaraoke.com](https://neurokaraoke.com) and the
Neuro Karaoke clients (Android phone / TV / Car, desktop, iOS concept).

Everything here was derived from client source code and from probing the live API. It is
**not an official specification** — endpoints may change without notice, and no rate limits are
published. Be a good citizen.

---

## Hosts

| Name | Base URL | Purpose |
|------|----------|---------|
| **API** | `https://api.neurokaraoke.com` | Primary API — catalog, playlists, user data, media, stats |
| **IDK** | `https://idk.neurokaraoke.com` | Mirror / auth host. Serves `/api/auth/*`, `/public/playlist/{id}`, and `/uploads/*` audio |
| **Socket** | `https://socket.neurokaraoke.com` | Radio state and game hub (also the WebSocket origin) |
| **Storage** | `https://storage.neurokaraoke.com` | Audio (`/audio`, `/user-audio`, `/soundbites`) and images (`/images`) |
| **Images** | `https://images.neurokaraoke.com` | Cloudflare Images CDN |
| **Radio** | `https://radio.twinskaraoke.com` | AzuraCast — Icecast stream + now-playing API |

> The `/api/auth/*` endpoints answer on **both** `api.` and `idk.`. The clients in this repo use
> `idk.` for auth and `api.` for everything else.

---

## Endpoint index

### [Authentication](Authentication)

| Method | Endpoint | Auth |
|---|---|---|
| POST | [`/api/auth/discord-token`](Authentication#3-discord-token-exchange) | — |
| POST | [`/api/auth/login`](Authentication#usernamepassword-login) | — |
| POST | [`/api/auth/register`](Authentication#register) | — |
| GET | [`/api/auth/me`](Authentication#current-user) | Bearer |
| POST | [`/api/auth/qr-session`](Authentication#qr-device-login) | — |
| GET | [`/api/auth/qr-session/{sessionId}`](Authentication#qr-device-login) | — |
| POST | [`/api/auth/pairing-code`](Authentication#pairing-code-device-linking) | Bearer |
| POST | [`/api/auth/redeem-code`](Authentication#pairing-code-device-linking) | — |

### [Songs](Songs)

| Method | Endpoint | Auth |
|---|---|---|
| GET | [`/api/songs`](Songs#list-the-whole-catalog) | — |
| POST | [`/api/songs`](Songs#search--filter-the-catalog) | — |
| GET | [`/api/songs/{id}`](Songs#get-song-details) | — |
| GET | [`/api/songs/count`](Songs#catalog-size) | — |
| GET | [`/api/songs/random`](Songs#random-songs) | — |
| GET | [`/api/songs/{id}/lyrics`](Lyrics#first-party-synced-lyrics) | — |
| PUT | [`/api/songs/playCount/{id}`](Songs#report-a-play) | optional |
| POST | [`/api/songs/{id}/similar`](Songs#similar-songs) | — |
| POST | [`/api/songs/{id}/metadata`](Songs#update-song-metadata) | Bearer |
| DELETE | [`/api/songs/{id}`](Songs#delete-a-song) | Bearer |
| GET | [`/api/polls/song/{id}`](Songs#song-poll-results) | — |
| GET | [`/api/themes/{id}`](Songs#theme-detail) | — |

### [Playlists & Setlists](Playlists)

| Method | Endpoint | Auth |
|---|---|---|
| GET | [`/public/playlist/{id}`](Playlists#public-playlist-with-songs) | — |
| GET | [`/api/playlists`](Playlists#official-setlists) | — |
| GET | [`/api/playlist/public`](Playlists#public--community-playlists) | — |
| GET | [`/api/playlist/{id}`](Playlists#playlist-detail) | optional |

### [User Library](User-Library)

| Method | Endpoint | Auth |
|---|---|---|
| GET | [`/api/favorites/type`](User-Library#list-favorites) | Bearer |
| PUT | [`/api/user/favorites/{songId}`](User-Library#add--remove-a-favorite) | Bearer |
| DELETE | [`/api/user/favorites/{songId}`](User-Library#add--remove-a-favorite) | Bearer |
| GET | [`/api/user/favorites`](User-Library#list-favorites) | Bearer |
| GET | [`/api/user/playlists`](User-Library#list-your-playlists) | Bearer |
| POST | [`/api/playlist/save`](User-Library#create-a-playlist) | Bearer |
| PUT | [`/api/user/playlists/{id}`](User-Library#add-a-song-to-a-playlist) | Bearer |
| DELETE | [`/api/playlist/{id}/song/{songId}`](User-Library#remove-a-song-from-a-playlist) | Bearer |
| DELETE | [`/api/playlist/{id}`](User-Library#delete-a-playlist) | Bearer |
| GET | [`/api/user/songs`](User-Library#your-uploads) | Bearer |
| GET | [`/api/user/upload-limits`](User-Library#upload-limits) | Bearer |
| GET · PUT | [`/api/user/preferences`](User-Library#server-side-preferences) | Bearer |

### [Profile & Badges](Profile-and-Badges)

| Method | Endpoint | Auth |
|---|---|---|
| GET | [`/api/badge/profile`](Profile-and-Badges#profile--badges) | Bearer |
| GET | [`/api/badge/all`](Profile-and-Badges#all-badges) | Bearer |
| POST | [`/api/user/avatar`](Profile-and-Badges#upload-an-avatar) | Bearer |

### [Lyrics](Lyrics)

| Method | Endpoint | Auth |
|---|---|---|
| GET | [`/api/songs/{id}/lyrics`](Lyrics#first-party-synced-lyrics) | — |
| POST | [`/api/lyrics/translate`](Lyrics#translate-lyrics) | Bearer |
| GET | [`lrclib.net/api/get`](Lyrics#lrclib-fallback) | — |
| GET | [`lrclib.net/api/search`](Lyrics#lrclib-fallback) | — |

### [Artists](Artists)

| Method | Endpoint | Auth |
|---|---|---|
| GET | [`/api/artists`](Artists#list-all-artists) | — |
| GET | [`/api/artist/{id}`](Artists#artist-detail) | — |

### [Media Gallery](Media-Gallery)

| Method | Endpoint | Auth |
|---|---|---|
| GET | [`/api/media/gallery`](Media-Gallery#browse-the-gallery) | — |
| GET | [`/api/media/tags`](Media-Gallery#tag-cloud) | — |
| GET | [`/api/media/artists`](Media-Gallery#art-artists) | — |
| GET · PUT · DELETE | [`/api/media/{id}`](Media-Gallery#single-media-item) | Bearer for writes |

### [Videos & Quotes](Videos-and-Quotes)

| Method | Endpoint | Auth |
|---|---|---|
| GET | [`/api/videos`](Videos-and-Quotes#list-videos) | — |
| GET | [`/api/videos/categories`](Videos-and-Quotes#video-categories) | — |
| GET · PUT · DELETE | [`/api/video/{id}`](Videos-and-Quotes#single-video) | Bearer for writes |
| GET | [`/api/quotes`](Videos-and-Quotes#list-quotes) | — |
| GET · DELETE | [`/api/quotes/{id}`](Videos-and-Quotes#single-quote) | Bearer for delete |

### [Soundbites](Soundbites)

| Method | Endpoint | Auth |
|---|---|---|
| GET | [`/api/soundbites`](Soundbites#list-soundbites) | — |
| GET · PUT · DELETE | [`/api/soundbites/{id}`](Soundbites#single-soundbite) | Bearer for writes |
| PUT | [`/api/soundbites/{id}/play`](Soundbites#report-a-play) | — |

### [Explore & Stats](Explore-and-Stats)

| Method | Endpoint | Auth |
|---|---|---|
| GET | [`/api/explore/trendings`](Explore-and-Stats#trending-songs) | — |
| GET | [`/api/stats/cover-distribution`](Explore-and-Stats#cover-distribution) | — |
| GET | [`/api/notification/broadcasts`](Explore-and-Stats#site-broadcasts) | Bearer |

### [Radio](Radio)

| Method | Endpoint | Host |
|---|---|---|
| GET | [`/api/radio/current-state`](Radio#current-radio-state) | Socket |
| GET | [`/api/gamehub/scheduled/info`](Radio#game-hub-schedule) | Socket |
| GET | [`/listen/neuro_21/radio.mp3`](Radio#audio-stream) | Radio |
| GET | [`/api/nowplaying/neuro_21`](Radio#azuracast-now-playing) | Radio |
| GET | [`/api/nowplaying_static/neuro_21.json`](Radio#azuracast-now-playing) | Radio |
| GET | [`/api/station/neuro_21`](Radio#azuracast-station-info) | Radio |
| GET | [`/api/stations`](Radio#azuracast-station-info) | Radio |
| GET | [`/api/status`](Radio#azuracast-station-info) | Radio |

### Guides

- **[Common Patterns](Common-Patterns)** — media URL resolution, shared object shapes, pagination, errors
- **[Realtime](Realtime)** — WebSocket services (chat, game chat, radio chat, listen-along)
- **[Third-Party APIs](Third-Party-APIs)** — Discord OAuth, LRCLIB, GitHub releases, Bunny Stream, Cloudflare Images

---

## Conventions at a glance

- **Auth** is `Authorization: Bearer <JWT>`. The JWT is issued by NeuroKaraoke, **not** by Discord — see [Authentication](Authentication).
- **Anonymous play counts** use an `x-guest-id: <uuid>` header instead of a bearer token.
- **Errors** are usually a bare JSON string (`"Attempted to perform an unauthorized operation."`) or plain text, not a structured object. Branch on the status code, not the body.
- **Booleans in query strings** are .NET-style: `True` / `False`, not `true` / `false`.
- Two **pagination styles** coexist: `?page=&pageSize=` (1-based) and `?startIndex=&pageSize=` (0-based offset). See [Common Patterns](Common-Patterns#pagination).
- The same logical song is returned in **at least four different shapes** depending on the endpoint. See [Common Patterns — Song shapes](Common-Patterns#the-four-song-shapes).

## Verification legend

Every endpoint below carries one of these markers.

| Symbol | Meaning |
|---|---|
| ✅ | Request **and** response shape confirmed against the live API |
| 🔍 | Route + allowed methods confirmed via `OPTIONS`; body shape inferred from client code |
| 📝 | Documented from client source only — not re-verified live |
