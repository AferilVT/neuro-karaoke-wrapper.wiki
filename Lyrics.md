# Lyrics

Three sources, in the order the clients try them:

1. [First-party synced lyrics](#first-party-synced-lyrics) — `/api/songs/{id}/lyrics`
2. [LRCLIB](#lrclib-fallback) — public community lyrics database
3. [Translation](#translate-lyrics) — overlays a second language on lines you already have

---

## First-party synced lyrics

✅ **`GET /api/songs/{songId}/lyrics`**

```
GET https://api.neurokaraoke.com/api/songs/005c9cb9-a671-41b4-afcd-af5e76ade068/lyrics
```

No auth. Returns an empty array when the song has no lyrics — check `hasLyrics` on the
[song object](Songs#list-the-whole-catalog) first to skip the round trip.

### Response — `200 OK` — JSON array

```json
[
  { "time": "00:00:05.3700000", "text": "First lyric line" },
  { "time": "00:00:10.1200000", "text": "Second lyric line" }
]
```

| Field | Type | Description |
|---|---|---|
| `time` | string | .NET `TimeSpan`: `HH:mm:ss.fffffff` (up to **7** fractional digits) |
| `text` | string | The line |

Lines are not guaranteed to be sorted. Sort by timestamp after parsing.

### Parsing the timestamp

Truncate the fractional part to 3 digits for milliseconds:

```js
function parseTimeSpan(time) {
  const [h, m, rest] = time.split(":");
  const [s, frac = ""] = rest.split(".");
  const ms = parseInt(frac.slice(0, 3).padEnd(3, "0") || "0", 10);
  return (+h * 3600 + +m * 60 + +s) * 1000 + ms;
}
```

`"00:01:30.5000000"` → `90500`.

> ⚠️ Standard date/time parsers choke on 7 fractional digits. Split the string manually rather
> than reaching for `Instant.parse` or `SimpleDateFormat`.

### Finding the song ID

Lyrics are keyed by **song UUID**, and the audio URL is often all you have. Two ways to map:

1. **From setlists** — call
   [`GET /api/playlists?…&isSetlist=True`](Playlists#official-setlists), walk every
   `songListDTOs[]`, and match `absolutePath` against your audio URL with the storage host
   stripped.
2. **From the catalog** — call [`POST /api/songs`](Songs#search--filter-the-catalog) once with a
   large `pageSize` and build an `absolutePath → id` map. This is what the clients do; they
   build the map lazily behind a mutex and reuse it for the session.

> ⚠️ Passing an **audio URL** where a UUID is expected fails silently — you get an empty array,
> not an error.

---

## Translate lyrics

📝 **`POST /api/lyrics/translate`** — Bearer

Sends lines you already have and gets translations back, aligned index-for-index.

```http
POST https://api.neurokaraoke.com/api/lyrics/translate
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "songID": "005c9cb9-a671-41b4-afcd-af5e76ade068",
  "lyrics": [
    { "time": 5.37,  "text": "First lyric line" },
    { "time": 10.12, "text": "Second lyric line" }
  ]
}
```

| Field | Type | Description |
|---|---|---|
| `songID` | string | Song UUID — note the capital `ID` |
| `lyrics[].time` | number | Offset in **seconds** (a float), not milliseconds and not a TimeSpan string |
| `lyrics[].text` | string | Source line |

### Response — `200 OK`

Three shapes are accepted by the clients; handle whichever arrives:

```json
{ "translations": ["第一行", "第二行"] }
```

```json
{ "lines": [{ "text": "第一行" }, { "text": "第二行" }] }
```

```json
{ "items": [{ "text": "第一行" }, { "text": "第二行" }] }
```

### Merge rule

The contract is **positional**. Clients only apply translations when
`translations.length === lines.length`; otherwise they discard the whole response rather than
risk misaligning lines. Blank translations, and translations identical to the source, are
skipped.

> The time unit differs between the two lyric endpoints: `/api/songs/{id}/lyrics` returns a
> TimeSpan **string**, while `/api/lyrics/translate` wants **float seconds**. Convert.

---

## LRCLIB fallback

Public third-party database at `https://lrclib.net/api`. Used when the first-party endpoint
returns nothing. Send a descriptive `User-Agent` — LRCLIB asks for one.

### Exact lookup

✅ **`GET https://lrclib.net/api/get`**

```
GET https://lrclib.net/api/get?track_name={track}&artist_name={artist}
```

| Status | Meaning |
|---|---|
| `200` | Match found |
| `404` | No exact match — fall through to search |

### Search

✅ **`GET https://lrclib.net/api/search`**

```
GET https://lrclib.net/api/search?q={track}%20{artist}
```

Returns an array; clients take the first result.

### Response object (both endpoints)

```json
{
  "id": 12345,
  "trackName": "Subways of Your Mind",
  "artistName": "FEX",
  "albumName": "…",
  "syncedLyrics": "[00:05.37]First lyric line\n[00:10.12]Second lyric line",
  "plainLyrics": "First lyric line\nSecond lyric line"
}
```

| Field | Type | Description |
|---|---|---|
| `syncedLyrics` | string? | LRC format. Prefer this |
| `plainLyrics` | string? | Untimed fallback |

Both may be the literal string `"null"` — treat that as absent.

### LRC parsing

```
[mm:ss.xx]lyric text
```

Two-digit fractions are **centiseconds** (multiply by 10); three-digit fractions are already
milliseconds. When only `plainLyrics` exists, clients assign synthetic 3-second timestamps so
the same renderer works — the display is then untimed, so don't scroll to it.

---

## Client reference

| Client | Implementation |
|---|---|
| Android | `data/api/LyricsApi.kt`, `NeuroKaraokeApi.fetchSongLyrics` |
| Desktop (Avalonia) | `Core/Api/LyricsApi.cs`, `Core/Api/LyricsParser.cs` |
