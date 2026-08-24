# Radio

A 24/7 Icecast stream of the karaoke catalog. Two independent systems back it:

| System | Host | Gives you |
|---|---|---|
| **NeuroKaraoke socket** | `socket.neurokaraoke.com` | Rich song metadata, cover art, queue, history |
| **AzuraCast** | `radio.twinskaraoke.com` | The audio stream itself, plus precise playback position |

Clients call **both** — the socket for what is playing, AzuraCast for how far into it we are.

---

## Current radio state

✅ **`GET /api/radio/current-state`** — host: **Socket**

```
GET https://socket.neurokaraoke.com/api/radio/current-state
```

No auth.

### Response — `200 OK`

```json
{
  "current": {
    "id": "7e2694da-fd10-4174-8dad-84a0e0427a64",
    "title": "Enemy",
    "opus": "song-opus/7e2694da-….ogg",
    "oss": "audio/Imagine Dragons, JID - Enemy (Neuro.v3).mp3",
    "absolutePath": "audio/Imagine%20Dragons%2C%20JID%20-%20Enemy%20%28Neuro.v3%29.mp3",
    "playCount": 3248,
    "duration": 170,
    "streamDate": "2023-08-02T00:00:00",
    "coverArtists": ["Neuro"],
    "originalArtists": ["Imagine Dragons", "JID"],
    "coverArt": { "cloudflareId": "f152105f-…", "credit": null, "…": null },
    "hasLyrics": true,
    "hls": "…"
  },
  "upcoming": [ /* same shape */ ],
  "history":  [ /* same shape */ ],
  "listenerCount": 20,
  "offline": false,
  "playlistName": "…"
}
```

| Field | Type | Description |
|---|---|---|
| `current` | object? | Now playing. `null` when offline |
| `upcoming` | array | Queue ahead. Typically 1 entry |
| `history` | array | Recently played. Typically 5 entries |
| `listenerCount` | int | Current listeners |
| `offline` | bool | Stream is down |
| `playlistName` | string? | Which rotation is running |

> The song objects here are ordinary [catalog song](Common-Patterns#2-catalog-song) objects — the
> same shape `GET /api/songs` returns, with `coverArtists` / `originalArtists` as **string
> arrays**.

### What it does *not* tell you

There is **no playback position**. `currentProgress` is not present in the response — clients
that expect it read `null` and fall back to `0`. Get the real position from
[AzuraCast](#azuracast-now-playing).

### Cover art

Radio cover art resolves to the `/public` Cloudflare variant:

```
https://images.neurokaraoke.com/WxURxyML82UkE7gY-PiBKw/{coverArt.cloudflareId}/public
```

Art credit comes from `coverArt.credit`, falling back to composing it from
`coverArt.artist.name` and `coverArt.artist.socialLink`. See
[Common Patterns](Common-Patterns#art-credit).

---

## Audio stream

**`GET https://radio.twinskaraoke.com/listen/neuro_21/radio.mp3`**

A continuous Icecast MP3 stream, not a REST endpoint. Hand it to a streaming-capable player
(`<audio>`, ExoPlayer, LibVLC, ffplay, VLC). It never ends and has no `Content-Length`, so
progress bars must be driven from the metadata endpoints, not the player.

`neuro_21` is the AzuraCast station shortcode.

---

## AzuraCast now playing

✅ **`GET /api/nowplaying_static/neuro_21.json`** — host: **Radio**

The static variant is a cached flat file — cheap, and the one the clients poll.

```json
{
  "station": { "id": 21, "name": "…", "shortcode": "neuro_21", "listen_url": "…", "…": null },
  "listeners": { "total": 20, "unique": 20, "current": 20 },
  "live": { "is_live": false, "streamer_name": "" },
  "now_playing": {
    "sh_id": 123456,
    "played_at": 1756060000,
    "duration": 170,
    "playlist": "…",
    "streamer": "",
    "is_request": false,
    "song": { "id": "…", "text": "Artist - Title", "artist": "…", "title": "…", "art": "…" },
    "elapsed": 62,
    "remaining": 108
  },
  "playing_next": { /* same shape */ },
  "song_history": [ /* same shape */ ],
  "is_online": true,
  "cache": "…"
}
```

| Field | Why you want it |
|---|---|
| `now_playing.elapsed` | **Seconds into the current track** — the progress bar |
| `now_playing.duration` | Track length in seconds |
| `now_playing.remaining` | Seconds left |
| `listeners.current` | Live listener count (cross-check against the socket's `listenerCount`) |
| `is_online` | Whether the station is broadcasting |

### Client pattern

1. `GET socket.neurokaraoke.com/api/radio/current-state` → title, artists, cover art, queue
2. `GET radio.twinskaraoke.com/api/nowplaying_static/neuro_21.json` → `elapsed` + `duration`
3. Merge; if step 2 fails, keep step 1's metadata and show no progress

Step 2 is treated as best-effort with a shorter timeout (5 s vs 10 s) precisely because it is
only garnish.

✅ **`GET /api/nowplaying/neuro_21`** is the live (uncached) variant of the same document. Prefer
the static file for polling.

---

## AzuraCast station info

Standard AzuraCast public API, all on `radio.twinskaraoke.com`:

| Endpoint | Status | Returns |
|---|---|---|
| `GET /api/stations` | ✅ `200` | Every station on the server |
| `GET /api/station/neuro_21` | ✅ `200` | Station detail: name, description, `listen_url`, `playlist_m3u_url`, `is_public`, `requests_enabled` |
| `GET /api/status` | ✅ `200` | Server health |
| `GET /api/station/neuro_21/schedule` | ✅ `200` | Upcoming scheduled playlists / events |
| `GET /api/station/neuro_21/history` | ⛔ `403` | Restricted — use `song_history` from now-playing instead |

Full documentation for these lives in the [AzuraCast API docs](https://www.azuracast.com/docs/developers/apis/).

---

## Game hub schedule

✅ **`GET /api/gamehub/scheduled/info`** — host: **Socket**

```json
{ "active": false }
```

Whether a scheduled multiplayer event (music quiz / battle royale) is running. When `active` is
true the payload presumably carries session details — it has only ever been observed as `false`
from here.

The games themselves run over WebSockets — see [Realtime](Realtime).

---

## Radio songs are not catalog songs

Radio entries reuse catalog song IDs, but their audio is the **stream**, not a per-song file.
Clients namespace them (`radio_<id>`) to keep them out of favorites and play-count reporting —
[`PUT /api/songs/playCount/{id}`](Songs#report-a-play) explicitly rejects IDs with that prefix.

---

## Client reference

| Client | Implementation |
|---|---|
| Android | `data/api/RadioApi.kt` |
| Desktop (Avalonia) | `Core/Api/RadioApi.cs` |
