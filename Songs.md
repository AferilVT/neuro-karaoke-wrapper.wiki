# Songs

## 4.1 Get Song Lyrics

Fetches synced lyrics for a specific song.

```
GET https://api.neurokaraoke.com/api/songs/{songId}/lyrics
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `songId` | string | Song UUID (from `songListDTOs[].id` in setlist data) |

### Response — `200 OK` — JSON Array

```json
[
  {
    "time": "00:00:05.3700000",
    "text": "First lyric line"
  },
  {
    "time": "00:00:10.1200000",
    "text": "Second lyric line"
  }
]
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `time` | string | Timestamp in .NET TimeSpan format: `HH:mm:ss.fffffff` |
| `text` | string | Lyric text for this timestamp |

### TimeSpan Parsing

The `time` field uses .NET's `TimeSpan` format: `HH:mm:ss.fffffff` (hours, minutes, seconds, up to 7 fractional digits).

**Example:** `"00:01:30.5000000"` = 90500 milliseconds

To convert to milliseconds, truncate the fractional part to 3 digits:

```js
function parseTimeSpan(time) {
  const [h, m, rest] = time.split(":");
  const [s, frac] = rest.split(".");
  const ms = parseInt(frac.substring(0, 3));
  return (parseInt(h) * 3600 + parseInt(m) * 60 + parseInt(s)) * 1000 + ms;
}
```

### Song ID Lookup

To find a song's UUID from its audio URL:

1. Fetch setlists via [`GET /api/playlists?startIndex=0&pageSize=200&isSetlist=True&year=0`](Playlists#12-get-official-setlists)
2. Iterate `songListDTOs` arrays in each playlist
3. Match `absolutePath` (e.g., `audio/Song.mp3`) against the audio URL path (strip the `https://storage.neurokaraoke.com/` prefix)
