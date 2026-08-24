# Songs

The song catalog. Note that the same song comes back in **different shapes** depending on which
endpoint you ask — see [Common Patterns — The four song shapes](Common-Patterns#the-four-song-shapes)
before writing a parser.

---

## List the whole catalog

✅ **`GET /api/songs`**

```
GET https://api.neurokaraoke.com/api/songs
```

Returns the **entire** catalog as a bare JSON array — no envelope, no pagination, ~1,500 songs
and several MB. Use [`POST /api/songs`](#search--filter-the-catalog) if you want paging or
filtering.

### Response — `200 OK` — JSON array of [catalog song](Common-Patterns#2-catalog-song)

```json
[
  {
    "id": "005c9cb9-a671-41b4-afcd-af5e76ade068",
    "title": "Subways of Your Mind",
    "opus": "song-opus/005c9cb9-a671-41b4-afcd-af5e76ade068.ogg",
    "oss": "audio/FEX - Subways of Your Mind (Evil.v1).mp3",
    "cnPath": "audio/FEX - Subways of Your Mind (Evil.v1).mp3",
    "absolutePath": "audio/FEX%20-%20Subways%20of%20Your%20Mind%20%28Evil.v1%29.mp3",
    "playCount": 3423,
    "duration": 243,
    "streamDate": "2025-07-23T00:00:00",
    "dateAdded": null,
    "coverArtists": ["Evil"],
    "originalArtists": ["FEX"],
    "genres": null,
    "coverArt": null,
    "thumbnailArt": null,
    "order": 0,
    "hasLyrics": true,
    "userUploaded": false,
    "videoId": null,
    "hls": "c3c3c6f9-e7a1-4b.../playlist.m3u8"
  }
]
```

| Field | Type | Description |
|---|---|---|
| `id` | string | Song UUID — the key for lyrics, polls, favorites |
| `title` | string | Song title |
| `opus` | string? | Opus/OGG variant path on storage |
| `oss` | string? | Un-encoded MP3 path |
| `cnPath` | string? | China-CDN path |
| `absolutePath` | string | **URL-encoded** MP3 path — prepend the storage host |
| `playCount` | int | Server-side play count |
| `duration` | int | Seconds |
| `streamDate` | string | ISO 8601 — when it was sung on stream |
| `coverArtists` | string[] | Performer names: `Neuro`, `Evil`, `Vedal`, … |
| `originalArtists` | string[] | Original artist names |
| `coverArt` | object? | [Media object](Common-Patterns#media-object), often `null` in list view |
| `hasLyrics` | bool | Whether [`/api/songs/{id}/lyrics`](Lyrics#first-party-synced-lyrics) will return anything |
| `userUploaded` | bool | Community upload rather than an official karaoke cut |
| `hls` | string? | Bunny Stream HLS path for the video, when one exists |

> `absolutePath` is URL-encoded but `oss` / `cnPath` are not. Use `absolutePath` when building a
> URL and you will not have to escape anything yourself.

---

## Search / filter the catalog

✅ **`POST /api/songs`**

```
POST https://api.neurokaraoke.com/api/songs
Content-Type: application/json
```

Same data as the GET form, but paged, sorted, and filterable. This is what clients use to build
a local index.

### Request body

```json
{
  "search": null,
  "page": 0,
  "pageSize": 5000,
  "sortBy": "KaraokeDate",
  "sortDesc": true,
  "genreIds": null,
  "themeIds": null,
  "moodIds": null,
  "artistIds": null,
  "coverArtistIds": null,
  "energyLevel": null,
  "tempo": null,
  "key": null,
  "karaokeStart": null,
  "karaokeEnd": null
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `search` | string? | `null` | Free-text over title and artists |
| `page` | int | `0` | **Zero-based** page index |
| `pageSize` | int | — | Results per page. Clients use `5000` to slurp everything in one call |
| `sortBy` | string | `"KaraokeDate"` | e.g. `KaraokeDate`, `Title`, `PlayCount` |
| `sortDesc` | bool | `true` | Descending |
| `genreIds` | string[]? | `null` | Genre UUIDs — get them from [`/api/songs/{id}`](#get-song-details) `genres[]` |
| `themeIds` | string[]? | `null` | Theme UUIDs |
| `moodIds` | string[]? | `null` | Mood UUIDs |
| `artistIds` | string[]? | `null` | Original-artist UUIDs |
| `coverArtistIds` | string[]? | `null` | Cover-performer UUIDs |
| `energyLevel` | int? | `null` | 1–10 |
| `tempo` | int? | `null` | BPM |
| `key` | string? | `null` | Camelot notation, e.g. `"2A"` |
| `karaokeStart` / `karaokeEnd` | string? | `null` | ISO 8601 date range |

### Response — `200 OK` — [paged envelope](Common-Patterns#pagination)

```json
{
  "items": [ /* catalog song objects, same as GET /api/songs */ ],
  "totalCount": 1539,
  "page": 0,
  "pageSize": 5000
}
```

> Unlike the GET form, `coverArt` here is usually a **populated** media object rather than `null`.

---

## Get song details

✅ **`GET /api/songs/{songId}`**

The richest representation: metadata, tag taxonomies, similar songs, videos, and the parent
setlist.

```
GET https://api.neurokaraoke.com/api/songs/005c9cb9-a671-41b4-afcd-af5e76ade068
```

> Returns **`204 No Content`** — not `404` — for an unknown ID. Check for an empty body.

### Response — `200 OK`

```json
{
  "id": "005c9cb9-a671-41b4-afcd-af5e76ade068",
  "title": "Subways of Your Mind",
  "audioUrl": "https://storage.neurokaraoke.com/audio/FEX%20-%20Subways...mp3",
  "opus": "song-opus/005c9cb9-....ogg",
  "cnPath": "audio/FEX - Subways of Your Mind (Evil.v1).mp3",
  "absolutePath": "audio/FEX%20-%20Subways%20of%20Your%20Mind%20%28Evil.v1%29.mp3",
  "duration": 243,
  "karaokeDate": "2025-07-23T00:00:00",
  "coverArtists": [{ "id": "…", "name": "Evil" }],
  "originalArtists": [{ "id": "…", "name": "FEX" }],
  "genres": [{ "id": "…", "name": "Electronic", "songCount": 87 }],
  "moods": [{ "id": "…", "name": "Dreamy" }],
  "themes": [{ "id": "…", "name": "Nostalgia" }],
  "metadata": { "tempoBPM": 120, "genre": "Synth-pop", "key": "2A", "energyLevel": 6, "language": "English", "…": null },
  "similarSongs": [ /* catalog song objects */ ],
  "coverArt": { /* media object */ },
  "videos": [ /* video objects */ ],
  "lyricsDTOs": [],
  "setlist": "July 23, 2025 Setlist",
  "setlistId": "9390b5fe-0347-432f-bd38-e22f2e932563",
  "playCount": 1117,
  "videoId": "b165df60-4f85-47f3-845e-db57089b4cf1",
  "neuroEmbed": null,
  "evilEmbed": null
}
```

### Top-level fields

| Field | Type | Description |
|---|---|---|
| `audioUrl` | string | Fully qualified audio URL — no assembly needed |
| `karaokeDate` | string | ISO 8601 stream date (called `streamDate` in list shapes) |
| `coverArtists` | object[] | **Objects** here, plain strings in list shapes |
| `originalArtists` | object[] | Same caveat |
| `genres` / `moods` / `themes` | object[] | `{id, name}` taxonomies. Feed the `id`s back into [`POST /api/songs`](#search--filter-the-catalog) filters |
| `metadata` | object | Extended metadata, see below |
| `similarSongs` | array | ~10 related songs in [catalog song](Common-Patterns#2-catalog-song) shape |
| `coverArt` | object? | Full [media object](Common-Patterns#media-object) |
| `videos` | array | Associated clips — see [Videos & Quotes](Videos-and-Quotes#video-object) |
| `lyricsDTOs` | array | Inline lyrics; almost always empty, use [`/lyrics`](Lyrics#first-party-synced-lyrics) |
| `setlist` / `setlistId` | string | Parent setlist name and UUID |
| `neuroEmbed` / `evilEmbed` | string? | Embed URLs for the two performer variants |

### `metadata` object

| Field | Type | Description |
|---|---|---|
| `tempoBPM` | int | Beats per minute |
| `genre` | string | Legacy free-text genre — prefer the `genres` array |
| `key` | string | Musical key in Camelot notation |
| `energyLevel` | int | 1–10 |
| `language` | string | Song language |
| `comments` | string? | Curator notes |
| `occasion` | string? | Suggested listening occasion |
| `description` | string? | Long-form description |
| `writers`, `composers`, `featuredArtists`, `publishers` | string? | Credits |
| `foreignTitle`, `englishTitle` | string? | Alternate titles |
| `updatedBy`, `updatedDate` | string? | Last edit provenance |

---

## Catalog size

✅ **`GET /api/songs/count`**

```
GET https://api.neurokaraoke.com/api/songs/count
```

Returns a bare integer, no JSON wrapper:

```
1539
```

Cheap way to detect that the catalog changed without downloading it.

---

## Random songs

✅ **`GET /api/songs/random`**

```
GET https://api.neurokaraoke.com/api/songs/random
```

A JSON array of [catalog song](Common-Patterns#2-catalog-song) objects with `coverArt`
populated. Good for a "surprise me" shuffle or a home-screen hero.

---

## Report a play

📝 **`PUT /api/songs/playCount/{songId}`** — Bearer **or** guest header

```http
PUT https://api.neurokaraoke.com/api/songs/playCount/005c9cb9-...
Authorization: Bearer <jwt>
```

or, for anonymous listeners:

```http
PUT https://api.neurokaraoke.com/api/songs/playCount/005c9cb9-...
x-guest-id: 6f1b0c4e-....
```

No request body. Any `2xx` means counted.

### Client convention

Clients in this repo fire this **once per song, after 30 seconds of listening**, and skip IDs
that are not server songs (locally-prefixed IDs such as `radio_…` or `local_…`).

---

## Similar songs

🔍 **`POST /api/songs/{songId}/similar`**

Only POST is allowed. The client apps in this repo read `similarSongs` from
[`GET /api/songs/{id}`](#get-song-details) instead, so the request body is not documented here.

## Update song metadata

🔍 **`POST /api/songs/{songId}/metadata`** — Bearer

Write endpoint for the `metadata` block. Curator/admin surface; not used by the clients here.

## Delete a song

🔍 **`DELETE /api/songs/{songId}`** — Bearer

Owner/admin deletion, primarily for user uploads. See [User Library](User-Library#your-uploads).

---

## Song poll results

✅ **`GET /api/polls/song/{songId}`**

Community rating of a specific karaoke performance.

```
GET https://api.neurokaraoke.com/api/polls/song/005c9cb9-a671-41b4-afcd-af5e76ade068
```

### Response — `200 OK` — JSON array

```json
[
  {
    "id": "17839621-c06d-4a8c-9802-13df08421dfc",
    "songId": "005c9cb9-a671-41b4-afcd-af5e76ade068",
    "songTitle": "Subways of Your Mind",
    "date": "2025-07-23T18:28:41",
    "totalVotes": 958,
    "masterpiece": 634,
    "amazing": 206,
    "good": 104,
    "bad": 14
  }
]
```

| Field | Type | Description |
|---|---|---|
| `id` | string | Poll UUID |
| `date` | string | ISO 8601 timestamp of the poll |
| `totalVotes` | int | Total votes cast |
| `masterpiece` / `amazing` / `good` / `bad` | int | Votes per rating tier |

> An **empty array is normal** — most songs have never been polled. It is an array because a song
> can be performed (and polled) more than once.

---

## Theme detail

✅ **`GET /api/themes/{themeId}`**

Expands one of the theme UUIDs from [`GET /api/songs/{id}`](#get-song-details).

```json
{
  "id": "…",
  "name": "Nostalgia",
  "description": "…",
  "songs": [ /* catalog song objects */ ],
  "relatedTags": ["…"]
}
```

> An unknown ID returns `200 OK` with **every field `null`**, not a `404`. Check `id != null`.
