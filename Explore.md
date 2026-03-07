# Explore

## 5.1 Trending Songs

Fetches trending songs ranked by play count over a given time window.

```
GET https://api.neurokaraoke.com/api/explore/trendings?days={days}
```

### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `days` | int | `7` | Time window in days for trending calculation |

### Response — `200 OK` — JSON Array

```json
[
  {
    "title": "Song Title",
    "originalArtists": ["Artist Name"],
    "coverArtists": ["Neuro-sama"],
    "absolutePath": "audio/Song%20Title.mp3",
    "duration": 240,
    "coverArt": {
      "cloudflareId": "abc123",
      "absolutePath": "",
      "credit": "Art by Artist"
    }
  }
]
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Song title |
| `originalArtists` | string[] | Array of original artist names |
| `coverArtists` | string[] | Array of cover performer names |
| `absolutePath` | string | Relative audio path (prepend storage URL) |
| `duration` | int | Song duration in seconds |
| `coverArt` | object | Cover art media object |
| `coverArt.cloudflareId` | string | Cloudflare Image ID |
| `coverArt.absolutePath` | string | Fallback image URL |
| `coverArt.credit` | string? | Art credit attribution |

### Audio URL Construction

Prepend `https://storage.neurokaraoke.com/` to `absolutePath`:

```
audio/Song.mp3 → https://storage.neurokaraoke.com/audio/Song.mp3
```

> **⚠️ Note:** Unlike the legacy playlist endpoint ([1.1](Playlists#11-get-playlist-with-songs)), this endpoint returns `originalArtists` and `coverArtists` as **arrays** instead of strings, and `coverArt` as a **nested object** instead of a URL string.
