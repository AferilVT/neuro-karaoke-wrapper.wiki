# Playlists & Setlists

Three concepts share one data model:

| Kind | `isSetList` | Where it comes from |
|---|---|---|
| **Setlist** | `true` | Official — one per karaoke stream |
| **Public playlist** | `false`, `isPublic: true` | Community-curated |
| **User playlist** | `false`, `isPublic: false` | Private, see [User Library](User-Library) |

---

## Public playlist (with songs)

✅ **`GET /public/playlist/{playlistId}`** — host: **IDK**

The lightest way to get a playlist and everything in it. No auth, no pagination, a flattened
song shape with audio URLs already resolved.

```
GET https://idk.neurokaraoke.com/public/playlist/c33f0038-3abc-4343-9ab9-f597581ce279
```

### Response — `200 OK`

```json
{
  "name": "BGM",
  "cover": "https://images.neurokaraoke.com/WxURxyML82UkE7gY-PiBKw/41bd7f0a-…/quality=80",
  "artCredit": "Art by LeeNarie - https://boosty.to/leenarie",
  "songs": [
    {
      "title": "Anniversary Mashup (2025) - LOFI",
      "originalArtists": ["Apol"],
      "coverArtists": [],
      "audioUrl": "https://storage.neurokaraoke.com/user-audio/adbeea1c-….m4a",
      "coverArt": null,
      "artCredit": null,
      "userUploaded": true
    }
  ]
}
```

| Field | Type | Description |
|---|---|---|
| `name` | string | Playlist display name |
| `cover` | string | Cover URL. May be absolute, a Cloudflare Images URL, or a storage-relative path |
| `artCredit` | string? | Credit for the playlist cover |
| `songs[].title` | string | Song title |
| `songs[].originalArtists` | string[] **or** string | See warning below |
| `songs[].coverArtists` | string[] **or** string | See warning below |
| `songs[].audioUrl` | string | **Fully qualified** audio URL |
| `songs[].coverArt` | string? | Cover URL; `null` means derive it from `audioUrl` |
| `songs[].artCredit` | string? | Per-song art credit |
| `songs[].userUploaded` | bool | Community upload |

> ⚠️ **`originalArtists` / `coverArtists` are polymorphic.** Current responses return **arrays**;
> older responses returned comma-joined **strings**. The Android and desktop parsers accept both,
> and so should yours.

> ⚠️ **User uploads live on a different host.** If `audioUrl` is relative and starts with
> `uploads/`, prepend `https://idk.neurokaraoke.com/`, not the storage host. See
> [Common Patterns — Audio URLs](Common-Patterns#audio-urls).

If `coverArt` is null, derive it: replace `/audio/` with `/images/` and the `.mp3` suffix with
`.jpg`, stripping any `.vN` version marker.

---

## Official setlists

✅ **`GET /api/playlists`**

```
GET https://api.neurokaraoke.com/api/playlists?startIndex=0&pageSize=200&isSetlist=True&year=0
```

### Query parameters

| Parameter | Type | Typical | Description |
|---|---|---|---|
| `startIndex` | int | `0` | Offset, **not** a page number |
| `pageSize` | int | `200` | Results per page |
| `isSetlist` | bool | `True` | .NET-style capitalisation. `True` restricts to official setlists |
| `year` | int | `0` | Filter by year; `0` means all years |

> Calling `/api/playlists` with **no query string** returns `401`. Always send the parameters.

### Response — `200 OK` — bare JSON array

Note: a **top-level array**, not the `{items, totalCount, …}` envelope other paged endpoints use.

```json
[
  {
    "id": "9390b5fe-0347-432f-bd38-e22f2e932563",
    "name": "July 23, 2025 Setlist",
    "description": null,
    "createdBy": null,
    "updatedBy": "soul1419",
    "media": null,
    "createdAt": "2025-07-23T00:00:00",
    "updatedAt": "2026-01-02T11:04:22.13",
    "totalDuration": 4821,
    "songCount": 19,
    "playCount": 12043,
    "favoriteCount": null,
    "playlistType": 0,
    "songListDTOs": [ /* catalog song objects */ ],
    "mosaicMedia": [ /* up to 4 media objects */ ],
    "genres": null,
    "editable": false,
    "deletable": false,
    "isPublic": true,
    "isSetList": true,
    "setListDate": "2025-07-23T00:00:00"
  }
]
```

| Field | Type | Description |
|---|---|---|
| `id` | string | Playlist UUID |
| `name` | string | Display name |
| `media` | object? | Cover [media object](Common-Patterns#media-object); frequently `null` for setlists |
| `mosaicMedia` | object[] | Up to 4 media objects for a 2×2 preview grid — the usual fallback when `media` is null |
| `songListDTOs` | array | Full [catalog song](Common-Patterns#2-catalog-song) objects, **not** stubs |
| `totalDuration` | int? | Sum of song durations, seconds |
| `songCount` / `playCount` / `favoriteCount` | int? | Counters |
| `setListDate` | string | ISO 8601 date the setlist was performed |
| `editable` / `deletable` | bool | Whether the calling user may modify it |
| `isSetList` | bool | Always `true` when filtered with `isSetlist=True` |
| `playlistType` | int? | Server-side classification |

> Because `songListDTOs` is fully populated, a single call with `pageSize=200` gives you the whole
> official catalog grouped by stream — this is how the clients build their offline index.

---

## Public / community playlists

✅ **`GET /api/playlist/public`**

```
GET https://api.neurokaraoke.com/api/playlist/public?startIndex=0&pageSize=500
```

### Query parameters

| Parameter | Type | Description |
|---|---|---|
| `startIndex` | int | Offset |
| `pageSize` | int | Results per page |
| `search` | string? | Free-text over playlist name |
| `sortBy` | string? | Sort field |
| `sortDescending` | bool? | .NET-style `True` / `False` |

### Response — `200 OK` — bare JSON array

Same object as [official setlists](#official-setlists), with these differences:

```json
[
  {
    "id": "c33f0038-3abc-4343-9ab9-f597581ce279",
    "name": "BGM",
    "description": null,
    "createdBy": "soul1419",
    "media": { "id": "…", "absolutePath": "/WxURxyML82UkE7gY-PiBKw/41bd7f0a-…", "…": null },
    "createdAt": "2026-03-01T22:45:08.887",
    "songCount": 19,
    "playCount": 559,
    "favoriteCount": 211,
    "songListDTOs": null,
    "mosaicMedia": null,
    "editable": false,
    "deletable": false
  }
]
```

| Difference | Detail |
|---|---|
| `createdBy` | Populated with the curator's username |
| `songListDTOs` | **`null`** — this is a listing, not a detail view |
| `mosaicMedia` | Usually `null`; fall back to `media` |
| `favoriteCount` | Populated |

To get the songs, follow up with [`GET /api/playlist/{id}`](#playlist-detail) or
[`GET /public/playlist/{id}`](#public-playlist-with-songs).

---

## Playlist detail

📝 **`GET /api/playlist/{playlistId}`** — Bearer optional

The authenticated counterpart to `/public/playlist/{id}`. Send a bearer token to see private
playlists you own and to have user-uploaded tracks included.

```http
GET https://api.neurokaraoke.com/api/playlist/c33f0038-…
Authorization: Bearer <jwt>
```

### Response — `200 OK`

Single playlist object in the [setlist shape](#official-setlists):

| Field | Type | Description |
|---|---|---|
| `id` | string | Playlist UUID |
| `name` | string | Display name |
| `description` | string | Description |
| `media` | object? | Cover [media object](Common-Patterns#media-object) |
| `mosaicMedia` | object[] | Preview tiles — clients take the first 4 |
| `songListDTOs` | array | Songs. Falls back to a `songs` key on some responses |
| `songCount` | int | Song count; default to `songListDTOs.length` if absent |
| `isPublic` | bool | Visibility |

`DELETE` on this same path deletes the whole playlist — see
[User Library](User-Library#delete-a-playlist).

---

## Method summary

Confirmed via `OPTIONS`:

| Path | Allowed methods |
|---|---|
| `/api/playlists` | `GET` |
| `/api/playlist/{id}` | `GET`, `DELETE` |
| `/api/playlist/save` | `GET`, `POST`, `DELETE` |
| `/api/playlist/{id}/song/{songId}` | `DELETE` |
| `/api/user/playlists` | `GET` |
| `/api/user/playlists/{id}` | `PUT` |

> The add/remove asymmetry is real and easy to get wrong: **adding** a song is
> `PUT /api/user/playlists/{id}?songId=…` while **removing** one is
> `DELETE /api/playlist/{id}/song/{songId}`. See [User Library](User-Library).
