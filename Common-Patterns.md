# Common Patterns

Read this before writing a client. Most of the friction in this API is not in the endpoints —
it is in the fact that the same data comes back in several shapes, and URLs need assembling from
three different hosts by three different rules.

---

## The four song shapes

A "song" appears in at least four incompatible forms. Write **one** tolerant parser and route
everything through it.

### 1. Public playlist song

From [`GET /public/playlist/{id}`](Playlists#public-playlist-with-songs).

```json
{
  "title": "…",
  "originalArtists": ["Apol"],
  "coverArtists": [],
  "audioUrl": "https://storage.neurokaraoke.com/user-audio/….m4a",
  "coverArt": null,
  "artCredit": null,
  "userUploaded": true
}
```

- **No `id`.** You cannot favorite these or fetch lyrics without mapping to a UUID first.
- `audioUrl` is **fully qualified**.
- `coverArt` is a **string or null**, not an object.
- `originalArtists` / `coverArtists` may be **arrays or comma-joined strings** depending on
  server version. Handle both.

### 2. Catalog song

From [`GET /api/songs`](Songs#list-the-whole-catalog), `POST /api/songs`,
[`/api/explore/trendings`](Explore-and-Stats#trending-songs), `songListDTOs[]`,
[`/api/songs/random`](Songs#random-songs), and [radio state](Radio#current-radio-state).
This is the workhorse.

```json
{
  "id": "…", "title": "…",
  "absolutePath": "audio/Song%20Name.mp3",
  "oss": "audio/Song Name.mp3",
  "coverArtists": ["Evil"],
  "originalArtists": ["FEX"],
  "coverArt": { /* media object, sometimes null */ },
  "duration": 243, "playCount": 3423, "hasLyrics": true, "userUploaded": false,
  "hls": "…/playlist.m3u8"
}
```

- Has an `id` — everything else keys off it.
- `absolutePath` is **relative and URL-encoded**; `oss`/`cnPath` are relative and **not** encoded.
- Artists are **string arrays**.

### 3. Song detail

From [`GET /api/songs/{id}`](Songs#get-song-details).

```json
{
  "audioUrl": "https://…",
  "coverArtists": [{ "id": "…", "name": "Evil" }],
  "originalArtists": [{ "id": "…", "name": "FEX" }],
  "genres": [{ "id": "…", "name": "…", "songCount": 87 }],
  "metadata": { … }, "similarSongs": [ … ], "setlist": "…"
}
```

- `audioUrl` is **fully qualified**.
- Artists are **object arrays**, not strings. This is the single most common parsing bug.
- Uses `karaokeDate`, where shape 2 uses `streamDate`.

### 4. Favorite entry

From [`GET /api/favorites/type?type=0`](User-Library#list-favorites).

```json
{ "id": "fav-uuid", "order": 0, "type": 0, "song": { /* shape 2 */ } }
```

The song is **wrapped**. And the array may itself be wrapped in an object under `songs`,
`items`, `favorites`, or `data`.

### Defensive parser sketch

```js
function parseSong(raw) {
  const o = raw.song ?? raw;                      // unwrap favorites

  const names = v =>
    Array.isArray(v) ? v.filter(Boolean).map(x => x.name ?? x)   // objects or strings
  : typeof v === "string" ? v.split(",").map(s => s.trim())      // legacy joined string
  : [];

  return {
    id:       o.id ?? o.songId ?? null,
    title:    o.title || o.name || null,
    artists:  names(o.originalArtists),
    covers:   names(o.coverArtists),
    audioUrl: resolveAudioUrl(o),
    coverUrl: resolveCoverUrl(o),
    duration: o.duration ?? 0,
    date:     o.karaokeDate ?? o.streamDate ?? null,
  };
}
```

Drop entries with no title rather than rendering "Unknown".

---

## Audio URLs

```js
function resolveAudioUrl(o) {
  if (o.audioUrl) return o.audioUrl;              // already absolute
  const p = o.absolutePath ?? "";
  if (!p) return null;
  if (p.startsWith("http")) return p;
  if (p.startsWith("uploads/") || p.startsWith("/uploads/"))
    return "https://idk.neurokaraoke.com/" + p.replace(/^\//, "");
  return "https://storage.neurokaraoke.com/" + p.replace(/^\//, "");
}
```

| Path prefix | Host | Content |
|---|---|---|
| `audio/…` | `storage.neurokaraoke.com` | Official karaoke cuts |
| `user-audio/…` | `storage.neurokaraoke.com` | Community uploads |
| `soundbites/…` | `storage.neurokaraoke.com` | [Soundbites](Soundbites) |
| `song-opus/…` | `storage.neurokaraoke.com` | Opus/OGG variants (`opus` field) |
| `uploads/…` | **`idk.neurokaraoke.com`** | Community uploads, older path |

> ⚠️ `uploads/` is the exception — it lives on IDK, not storage. Getting this wrong yields 404s
> only on user-uploaded songs, which is easy to miss in testing.

> Strip exactly **one** leading slash (`removePrefix("/")`, not `trimStart('/')`). Some paths
> legitimately begin with `//` and collapsing them breaks the URL.

---

## Image URL resolution

Four different image conventions coexist. Check in this order:

```js
function resolveMediaUrl(m, variant = "thumbnail") {
  if (!m) return null;
  const cf  = clean(m.cloudflareId);
  const abs = clean(m.absolutePath);

  if (cf)  return `https://images.neurokaraoke.com/WxURxyML82UkE7gY-PiBKw/${cf}/${variant}`;
  if (abs?.startsWith("/WxURxyML82UkE7gY-PiBKw/"))
    return `https://images.neurokaraoke.com${abs.replace(/\/(public|thumbnail)$/, "")}/${variant}`;
  if (abs?.startsWith("http")) return abs;
  if (abs) return "https://storage.neurokaraoke.com/" + abs.replace(/^\//, "");
  return null;
}

const clean = s => (s && s !== "null" && s.trim()) ? s.trim() : null;
```

> ⚠️ **The string `"null"`.** Several fields carry the four-character literal `"null"` rather than
> a JSON null. Every client here has a `cleanApiText` helper for exactly this. Guard for it.

### Cloudflare Images

```
https://images.neurokaraoke.com/{accountHash}/{cloudflareId}/{variant}
```

| | |
|---|---|
| Account hash | `WxURxyML82UkE7gY-PiBKw` |
| Variants seen | `public` (full), `thumbnail` (grids), `quality=80`, `512x512` |

If `absolutePath` **already contains** the account hash, do not insert it again — that is the
second branch above.

Which variant a client uses is inconsistent across the codebase and not enforced by the server:

| Surface | Variant |
|---|---|
| Playlist/setlist covers, song cover art | `thumbnail` |
| Radio cover art, badge icons | `public` |
| Soundbite images | `512x512` (already baked into `imageUrl`) |

### Deriving cover art from an audio URL

When a song has no `coverArt` at all, the file layout mirrors itself:

```js
audioUrl.replace("/audio/", "/images/")
        .replace(/\.v\d+\)?\.mp3$/, ".jpg")
        .replace(".mp3", ".jpg");
```

The `.vN` step matters: filenames like `Song (Evil.v1).mp3` must become `Song (Evil.jpg`-free —
strip the version marker before swapping the extension, or you get a 404.

---

## Media object

The shared shape behind `coverArt`, `media`, `mosaicMedia[]`, gallery items, and badge icons.

```json
{
  "id": "…",
  "fileName": "art.png",
  "contentType": "image/png",
  "description": null,
  "isAnimated": false,
  "credit": "Art by rukooo (@ruruk_o2)",
  "cloudflareId": "6f8e1580-…",
  "mediaStorageType": 1,
  "absolutePath": "/WxURxyML82UkE7gY-PiBKw/6f8e1580-…",
  "artist": { "id": "…", "name": "rukooo", "socialLink": "x.com/ruruk_o2", "userId": null, "arts": null },
  "upvotes": 2,
  "tagString": "1girl, red_eyes, solo, …",
  "mediaTag": 1,
  "isSensitive": false
}
```

| Field | Notes |
|---|---|
| `cloudflareId` | Preferred image key |
| `absolutePath` | Fallback; may be a Cloudflare path or a storage path |
| `credit` | Free-text art credit |
| `artist` | Art artist. `arts` is nulled to avoid recursion (except in [`/api/media/artists`](Media-Gallery#art-artists)) |
| `tagString` | Comma-space separated tag list — split on `", "` |
| `mediaTag` | `0` Neuro · `1` Evil · `2` Duet |
| `isSensitive` | NSFW flag |

### Art credit

Build the display string in this order:

1. `artCredit` (song-level), then `artCreditText`
2. `coverArt.credit`
3. Compose from `coverArt.artist`:
   `"Art by {name}"`, plus `" - {socialLink}"` when a social link exists

Social links usually have **no scheme** (`x.com/handle`) — prepend `https://` before making them
clickable.

---

## Performer enum

One enum, four call sites, consistent values:

| Value | Performer | Used by |
|---|---|---|
| `0` | Neuro | soundbite `tag`, quote `character`, media `mediaTag` |
| `1` | Evil | ″ |
| `2` | Duet / Vedal | ″ (labelled `Duet` for songs and art, `Vedal` for soundbites) |
| `3` | Other | ″ |

In song objects the same information arrives as **strings** in `coverArtists[]` (`"Neuro"`,
`"Evil"`, …) rather than as an int.

---

## Pagination

Three styles. Check which one the endpoint you are calling uses.

### A. Paged envelope — 1-based

Used by [`/api/soundbites`](Soundbites), [`/api/videos`](Videos-and-Quotes#list-videos),
[`/api/quotes`](Videos-and-Quotes#list-quotes),
[`/api/media/gallery`](Media-Gallery#browse-the-gallery).

```
?page=1&pageSize=30
```

```json
{ "items": [ … ], "totalCount": 18609, "page": 1, "pageSize": 30 }
```

### B. Paged envelope — 0-based

Used by [`POST /api/songs`](Songs#search--filter-the-catalog).

```json
{ "page": 0, "pageSize": 5000 }
```

Same envelope back, but the first page is `0`.

### C. Offset, bare array

Used by [`/api/playlists`](Playlists#official-setlists) and
[`/api/playlist/public`](Playlists#public--community-playlists).

```
?startIndex=0&pageSize=200
```

Returns a **top-level array** with no envelope and no total. To know whether more exist, keep
requesting until you get fewer than `pageSize` rows.

### Unpaginated

[`/api/songs`](Songs#list-the-whole-catalog), [`/api/artists`](Artists),
[`/api/media/tags`](Media-Gallery#tag-cloud), [`/api/media/artists`](Media-Gallery#art-artists),
and [`/api/explore/trendings`](Explore-and-Stats#trending-songs) take no paging at all. Two of
those are multi-megabyte — see the warnings on their pages.

---

## Query string conventions

Booleans are **.NET-style**, capitalised:

```
?isSetlist=True&sortDescending=False
```

Lowercase `true` may be silently ignored rather than rejected.

---

## Authentication headers

```http
Authorization: Bearer <jwt>
```

For anonymous play-count reporting only:

```http
x-guest-id: <uuid>
```

See [Authentication](Authentication).

---

## Errors

There is **no structured error envelope**. Branch on status codes.

| Status | Body seen | Meaning |
|---|---|---|
| `200` | Payload | OK |
| `204` | *empty* | Not found — [`/api/songs/{id}`](Songs#get-song-details) uses this instead of `404` |
| `400` | `"Quote not found"` | Bad request or unknown ID, depending on the route |
| `401` | `"Attempted to perform an unauthorized operation."` | Missing or expired token |
| `404` | — | No such route |
| `411` | — | Missing `Content-Length` — see [QR login](Authentication#qr-device-login) |
| `500` | `Failed to get badges` | Sometimes a genuine error, sometimes an auth failure in disguise |

Bodies are bare JSON strings or plain text. Never assume `{ "error": … }`.

### Non-404 "not found" cases

| Endpoint | Unknown ID gives |
|---|---|
| `/api/songs/{id}` | `204` with an empty body |
| `/api/themes/{id}` | `200` with every field `null` |
| `/api/quotes/{id}` | `400` `"Quote not found"` |
| `/api/artist/{id}` | `500` `"An unexpected error occurred"` |
| `/api/songs/{id}/lyrics` | `200` with `[]` |
| `/api/polls/song/{id}` | `200` with `[]` |

---

## Timeouts

What the clients in this repo use:

| Call | Connect | Read |
|---|---|---|
| Default | 10 s | 10 s |
| Profile / translate | 15 s | 15 s |
| Full catalog (`POST /api/songs`) | 15 s | 30 s |
| AzuraCast now-playing (best-effort) | 5 s | 5 s |

---

## Caching

No `ETag` or `Cache-Control` is published. Client-side conventions worth copying:

- **LRU cache playlists** — the Android client keeps 20.
- **Build the song-ID map once per session**, lazily, behind a mutex — see
  [Lyrics](Lyrics#finding-the-song-id).
- **Poll `GET /api/songs/count`** to detect catalog changes without downloading it.
- **Do not prefetch gallery images** — see the [cost warning](Media-Gallery).

---

## Route discovery

The server answers `OPTIONS` with an accurate `Allow` header, and returns no `Allow` at all for
routes that do not exist. That is how the method tables in this wiki were built:

```bash
curl -s -X OPTIONS -D - -o /dev/null https://api.neurokaraoke.com/api/user/playlists/abc \
  | grep -i '^allow:'
# allow: PUT
```

Two caveats:

- **Route collisions.** `/api/media/gallery` reports the same `Allow` as `/api/media/{id}`
  because it matches that pattern too. Always compare against a nonsense-ID control
  (`/api/media/zzz`) before believing a verb list.
- `Allow` tells you the method is routed, not that you are permitted to call it.
