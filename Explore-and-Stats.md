# Explore & Stats

Aggregates: what is popular right now, and how the catalog breaks down.

---

## Trending songs

✅ **`GET /api/explore/trendings`**

Most-played songs over a rolling window.

```
GET https://api.neurokaraoke.com/api/explore/trendings?days=7
```

No auth. Returns a **bare JSON array**, capped at **100** songs, already sorted most-played first.

### Query parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `days` | int | `7` | Window size |

> ⚠️ **Only `7`, `14`, and `30` are supported.** Every other value — `1`, `2`, `3`, `60`, `90`,
> `365` — returns an **empty array**, not an error and not a clamped result. Omitting the
> parameter behaves like `7`. Verified live across all nine values.

### Response — `200 OK` — JSON array

Ordinary [catalog song](Common-Patterns#2-catalog-song) objects, with `coverArt` populated:

```json
[
  {
    "id": "f6a5acfe-26be-4479-9b1c-937d3f9f4e0d",
    "title": "…",
    "absolutePath": "audio/….mp3",
    "playCount": 812,
    "duration": 214,
    "streamDate": "2025-11-02T00:00:00",
    "coverArtists": ["Neuro"],
    "originalArtists": ["…"],
    "coverArt": { "cloudflareId": "…", "absolutePath": "/WxURxyML82UkE7gY-PiBKw/…", "credit": "…" },
    "hasLyrics": true,
    "userUploaded": false,
    "hls": "…"
  }
]
```

`playCount` here is the **lifetime** total, not the count within the window — the window only
affects ordering and membership. Don't render it as "plays this week".

### Audio URL

Prepend the storage host to `absolutePath`:

```
audio/Song.mp3 → https://storage.neurokaraoke.com/audio/Song.mp3
```

See [Common Patterns — Audio URLs](Common-Patterns#audio-urls).

---

## Cover distribution

✅ **`GET /api/stats/cover-distribution`**

How the catalog splits across performers. Cheap, tiny, and a good "is the API up" probe.

```
GET https://api.neurokaraoke.com/api/stats/cover-distribution
```

### Response — `200 OK`

```json
{
  "totalSongs": 1539,
  "neuroCount": 630,
  "evilCount": 542,
  "duetCount": 213,
  "otherCount": 154
}
```

| Field | Type | Description |
|---|---|---|
| `totalSongs` | int | Total songs across all setlists |
| `neuroCount` | int | Covered by Neuro |
| `evilCount` | int | Covered by Evil |
| `duetCount` | int | Duets |
| `otherCount` | int | Everything else (Vedal, guests, uncategorised) |

> The four counts sum to `totalSongs`. Values above are live as of August 2026 — the earlier wiki
> recorded 1,264 and the desktop notes recorded 1,520, so expect this to drift upward.

`GET /api/songs/count` returns the same `totalSongs` figure as a bare integer if that is all you
need.

### There is no other `/api/stats/*` route

`overview`, `top-songs`, `summary`, `artists`, `genres`, `leaderboard`, and `karaoke-dates` were
all probed and none exist. `cover-distribution` is the whole stats surface.

---

## Site broadcasts

🔍 **`GET /api/notification/broadcasts`** — Bearer

Site-wide announcements. Unauthenticated it returns **`500`** with the plain-text body
`Failed to get broadcasts` — an auth failure surfacing as a server error, which is how the route
was confirmed. `OPTIONS` reports `Allow: GET, POST`; `POST` is the admin publish side.

No client in this repo implements it, so the payload shape is unknown.

---

## Client reference

| Client | Implementation |
|---|---|
| Android | `NeuroKaraokeApi.fetchTrendingSongs`, `NeuroKaraokeApi.fetchCoverDistribution` |
| Desktop (Avalonia) | `Core/Api/ExploreApi.cs`, `Core/Api/StatsApi.cs` |
