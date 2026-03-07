# Playlists

## 1.1 Get Playlist (with Songs)

Fetches a playlist's metadata and full song list.

```
GET https://idk.neurokaraoke.com/public/playlist/{playlistId}
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `playlistId` | string | UUID of the playlist |

### Response — `200 OK`

```json
{
  "name": "Setlist #42",
  "cover": "/images/setlist42.jpg",
  "songs": [
    {
      "title": "Song Title",
      "originalArtists": "Artist Name",
      "coverArtists": "Neuro-sama",
      "coverArt": "https://images.neurokaraoke.com/.../public",
      "audioUrl": "https://storage.neurokaraoke.com/audio/Song%20Title.mp3",
      "artCredit": "Art by Artist"
    }
  ]
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Playlist display name |
| `cover` | string | Cover image URL (may be relative path to storage) |
| `songs` | array | Array of song objects |
| `songs[].title` | string | Song title |
| `songs[].originalArtists` | string | Original artist(s) |
| `songs[].coverArtists` | string | Cover performer(s) (e.g., "Neuro-sama", "Evil Neuro") |
| `songs[].coverArt` | string | Cover art image URL (Cloudflare or absolute) |
| `songs[].audioUrl` | string | Direct URL to audio file (.mp3) |
| `songs[].artCredit` | string? | Art credit attribution |

> **Note:** If `cover` is a relative path (e.g., `/images/foo.jpg`), prepend `https://storage.neurokaraoke.com`.  
> If `coverArt` is empty, derive it from `audioUrl` by replacing `/audio/` with `/images/` and `.mp3` with `.jpg`.

---

## 1.2 Get Official Setlists

Fetches all official setlists with pagination support.

```
GET https://api.neurokaraoke.com/api/playlists?startIndex={startIndex}&pageSize={pageSize}&isSetlist={isSetlist}&year={year}
```

### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `startIndex` | int | `0` | Pagination offset |
| `pageSize` | int | `200` | Number of results per page |
| `isSetlist` | bool | `True` | Filter to official setlists only |
| `year` | int | `0` | Filter by year (`0` = all years) |

### Response — `200 OK` — JSON Array

```json
[
  {
    "id": "uuid-string",
    "name": "Setlist #42",
    "setListDate": "2025-06-15T00:00:00",
    "songCount": 12,
    "media": {
      "cloudflareId": "abc123",
      "absolutePath": "https://storage.neurokaraoke.com/images/cover.jpg"
    },
    "mosaicMedia": [
      {
        "cloudflareId": "def456",
        "absolutePath": ""
      }
    ],
    "songListDTOs": [
      {
        "id": "song-uuid",
        "absolutePath": "audio/Song%20Title.mp3",
        "title": "Song Title"
      }
    ]
  }
]
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Playlist UUID |
| `name` | string | Playlist display name |
| `setListDate` | string | ISO 8601 date of the setlist |
| `songCount` | int | Total songs in playlist |
| `media` | object | Cover image media object |
| `media.cloudflareId` | string | Cloudflare Image ID (use CDN URL pattern) |
| `media.absolutePath` | string | Fallback absolute URL to image |
| `mosaicMedia` | array | Up to 4 media objects for mosaic/preview grid |
| `songListDTOs` | array | Song references with IDs and audio paths |
| `songListDTOs[].id` | string | Song UUID (used for lyrics lookup) |
| `songListDTOs[].absolutePath` | string | Relative audio file path |

> **Image URL Resolution:**  
> If `cloudflareId` is present: `https://images.neurokaraoke.com/{cloudflareId}/public`  
> Otherwise fall back to `absolutePath`

---

## 1.3 Get Public Playlists

Fetches all community/public playlists.

```
GET https://api.neurokaraoke.com/api/playlist/public
```

### Response — `200 OK` — JSON Array

```json
[
  {
    "id": "uuid-string",
    "name": "My Playlist",
    "description": "A cool playlist",
    "songCount": 5,
    "createdBy": "username",
    "media": {
      "cloudflareId": "abc123",
      "absolutePath": ""
    },
    "mosaicMedia": [
      {
        "cloudflareId": "img1",
        "absolutePath": ""
      }
    ]
  }
]
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Playlist UUID |
| `name` | string | Playlist name |
| `description` | string? | Playlist description |
| `songCount` | int | Number of songs |
| `createdBy` | string? | Creator username |
| `media` | object | Cover image (same format as setlists) |
| `mosaicMedia` | array | Preview images (same format as setlists) |
