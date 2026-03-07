# Radio

## 6.1 Get Current Radio State

Fetches the current radio playback state including now playing, queue, and history.

```
GET https://socket.neurokaraoke.com/api/radio/current-state
```

### Response — `200 OK`

```json
{
  "current": {
    "id": "song-uuid",
    "title": "Song Title",
    "originalArtists": ["Artist"],
    "coverArtists": ["Neuro-sama"],
    "duration": 240,
    "coverArt": {
      "cloudflareId": "abc123",
      "credit": "Art credit"
    }
  },
  "upcoming": [],
  "history": [],
  "listenerCount": 42,
  "offline": false
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `current` | object? | Currently playing song (`null` if offline) |
| `upcoming` | array | Upcoming songs in queue |
| `history` | array | Recently played songs |
| `listenerCount` | int | Current number of listeners |
| `offline` | bool | Whether the radio is currently offline |

### Radio Song Object

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Song UUID |
| `title` | string | Song title |
| `originalArtists` | string[] | Original artist names |
| `coverArtists` | string[] | Cover performer names |
| `duration` | int | Duration in seconds |
| `coverArt.cloudflareId` | string | Cloudflare Image ID |
| `coverArt.credit` | string? | Art credit |

### Image CDN

Radio cover art uses the same Cloudflare Images CDN:

```
https://images.neurokaraoke.com/{cloudflareId}/public
```

---

## 6.2 Radio Audio Stream

Live audio stream via Icecast (MP3).

```
GET https://radio.twinskaraoke.com/listen/neuro_21/radio.mp3
```

- **Format:** MP3 audio stream (continuous)
- **Usage:** Connect with a streaming audio player — this is **not** a standard REST endpoint

> **Tip:** Use an audio library that supports streaming (e.g., `<audio>` element in browsers, `ffplay`, VLC, or platform-specific audio stream APIs).
