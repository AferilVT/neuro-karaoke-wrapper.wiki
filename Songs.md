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

Alternatively, use [`POST /api/songs`](#42-search-songs) to fetch the full song catalog and look up IDs directly.

---

## 4.2 Search Songs

Queries the full song catalog with pagination, sorting, and filtering. Useful for building a local song index.

```
POST https://api.neurokaraoke.com/api/songs
```

### Request Body — JSON

```json
{
  "search": null,
  "page": 0,
  "pageSize": 9999,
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

### Request Body Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `search` | string? | `null` | Text search query (matches song title, artists) |
| `page` | int | `0` | Page index (zero-based) |
| `pageSize` | int | `9999` | Number of results per page |
| `sortBy` | string | `"KaraokeDate"` | Sort field (e.g., `"KaraokeDate"`, `"Title"`) |
| `sortDesc` | bool | `true` | Sort in descending order |
| `genreIds` | string[]? | `null` | Filter by genre UUIDs |
| `themeIds` | string[]? | `null` | Filter by theme UUIDs |
| `moodIds` | string[]? | `null` | Filter by mood UUIDs |
| `artistIds` | string[]? | `null` | Filter by original artist UUIDs |
| `coverArtistIds` | string[]? | `null` | Filter by cover artist UUIDs |
| `energyLevel` | int? | `null` | Filter by energy level |
| `tempo` | int? | `null` | Filter by tempo (BPM) |
| `key` | string? | `null` | Filter by musical key |
| `karaokeStart` | string? | `null` | Filter by karaoke date range start (ISO 8601) |
| `karaokeEnd` | string? | `null` | Filter by karaoke date range end (ISO 8601) |

### Response — `200 OK`

```json
{
  "items": [
    {
      "id": "005c9cb9-a671-41b4-afcd-af5e76ade068",
      "title": "Subways of Your Mind",
      "absolutePath": "audio/FEX%20-%20Subways%20of%20Your%20Mind%20%28Evil.v1%29.mp3",
      "playCount": 1117,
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
      "hls": "c3c3c6f9-e7a1-4b75-8818-1f2a97a1559f/playlist.m3u8"
    }
  ],
  "totalCount": 1308,
  "page": 0,
  "pageSize": 9999
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `items` | array | Array of song objects |
| `totalCount` | int | Total number of matching songs |
| `page` | int | Current page index |
| `pageSize` | int | Requested page size |

### Song Object Fields (items)

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Song UUID |
| `title` | string | Song title |
| `absolutePath` | string | Relative audio path (prepend storage URL) |
| `playCount` | int | Total play count |
| `duration` | int | Duration in seconds |
| `streamDate` | string? | ISO 8601 date when the song was performed on stream |
| `dateAdded` | string? | ISO 8601 date when the song was added |
| `coverArtists` | string[] | Cover performer names |
| `originalArtists` | string[] | Original artist names |
| `genres` | object[]? | Genre tags (usually `null` in list view) |
| `coverArt` | object? | Cover art media object (usually `null` in list view) |
| `thumbnailArt` | object? | Thumbnail art media object |
| `order` | int | Sort order index |
| `hasLyrics` | bool | Whether synced lyrics are available |
| `userUploaded` | bool | Whether the song was user-uploaded |
| `videoId` | string? | Associated video UUID |
| `hls` | string? | HLS playlist path for streaming |

> **Tip:** Set `pageSize` to a large value (e.g., `9999`) to fetch the entire catalog in a single request for local indexing.

---

## 4.3 Get Song Details

Fetches expanded metadata for a single song, including genres, moods, themes, similar songs, videos, and cover art.

```
GET https://api.neurokaraoke.com/api/songs/{songId}
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `songId` | string | Song UUID |

### Response — `200 OK`

```json
{
  "id": "005c9cb9-a671-41b4-afcd-af5e76ade068",
  "title": "Subways of Your Mind",
  "audioUrl": "https://neurokaraoke.blob.core.windows.net/audio/FEX%20-%20Subways%20of%20Your%20Mind%20%28Evil.v1%29.mp3",
  "absolutePath": "audio/FEX%20-%20Subways%20of%20Your%20Mind%20%28Evil.v1%29.mp3",
  "duration": 243,
  "karaokeDate": "2025-07-23T00:00:00",
  "coverArtists": [
    { "id": "fa4c8599-99aa-4b77-ac10-336c88ec32b5", "name": "Evil" }
  ],
  "originalArtists": [
    { "id": "65c55908-8330-4b46-8cd5-a495da4c14cf", "name": "FEX" }
  ],
  "genres": [
    { "id": "2a398ff7-...", "name": "Post-Punk", "songCount": 0 }
  ],
  "moods": [
    { "id": "257fa93d-...", "name": "Atmospheric" }
  ],
  "themes": [
    { "id": "47a6c8d6-...", "name": "Mystery" }
  ],
  "metadata": {
    "tempoBPM": 124,
    "genre": "",
    "key": "2A",
    "energyLevel": 7,
    "language": "English",
    "comments": "None",
    "occasion": "Driving",
    "description": "Song description text...",
    "writers": null,
    "composers": null,
    "featuredArtists": null,
    "publishers": null,
    "updatedBy": null,
    "updatedDate": null,
    "foreignTitle": null,
    "englishTitle": null
  },
  "similarSongs": [
    {
      "id": "08324749-3aab-485b-99cb-9b1f3d5382e2",
      "title": "Sweet Dreams (Are Made of This)",
      "absolutePath": "audio/Eurythmics%20-%20Sweet%20Dreams%20%28Duet.v1%29%20%28Neuro%20%26%20Evil%29.mp3",
      "playCount": 1224,
      "duration": 209,
      "streamDate": "2024-08-07T00:00:00",
      "coverArtists": ["Neuro & Evil"],
      "originalArtists": ["Eurythmics"],
      "hasLyrics": true,
      "hls": "fd9403f1-2a35-4b2a-ae96-7a7b533dd7c2/playlist.m3u8"
    }
  ],
  "coverArt": {
    "id": "15a9b902-...",
    "fileName": "IMG_4013.png",
    "contentType": "image/png",
    "description": null,
    "credit": "Art by rukooo (@ruruk_o2)",
    "cloudflareId": "6f8e1580-54f0-4d48-5780-0a61b3e4d700",
    "mediaStorageType": 1,
    "absolutePath": "/WxURxyML82UkE7gY-PiBKw/6f8e1580-54f0-4d48-5780-0a61b3e4d700",
    "artist": {
      "id": "008cd589-...",
      "name": "rukooo",
      "socialLink": "x.com/ruruk_o2",
      "userId": null,
      "arts": null
    },
    "upvotes": 2,
    "tagString": "1girl, red_eyes, solo, ..."
  },
  "videos": [
    {
      "songId": "005c9cb9-...",
      "songTitle": "Subways of Your Mind",
      "id": "b165df60-...",
      "name": "Evil Neuro Sings \"Subways of Your Mind\" by FEX",
      "description": null,
      "contentType": "video/mp4",
      "absolutePath": "02288d17-250b-4d29-99ed-cda34d8bb449",
      "url": "https://player.mediadelivery.net/embed/02288d17-.../autoplay=false",
      "videoType": 0,
      "cloudflareId": null,
      "createdBy": "flashfire8",
      "thumbnailUrl": "https://vz-577614.b-cdn.net/.../thumbnail.jpg",
      "duration": 0,
      "width": 0,
      "height": 0,
      "createdDate": "2026-01-18T14:19:49.7097724"
    }
  ],
  "lyricsDTOs": [],
  "setlist": "July 23, 2025 Setlist",
  "setlistId": "9390b5fe-0347-432f-bd38-e22f2e932563",
  "playCount": 1117,
  "videoId": "b165df60-4f85-47f3-845e-db57089b4cf1"
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Song UUID |
| `title` | string | Song title |
| `audioUrl` | string | Direct audio URL (Azure Blob Storage) |
| `absolutePath` | string | Relative audio path |
| `duration` | int | Duration in seconds |
| `karaokeDate` | string | ISO 8601 date of the karaoke stream |
| `coverArtists` | object[] | Cover performers with `id` and `name` |
| `originalArtists` | object[] | Original artists with `id` and `name` |
| `genres` | object[] | Genre tags with `id`, `name`, and `songCount` |
| `moods` | object[] | Mood tags with `id` and `name` |
| `themes` | object[] | Theme tags with `id` and `name` |
| `metadata` | object | Extended song metadata |
| `similarSongs` | array | Related songs (same format as [4.2](#42-search-songs) song objects) |
| `coverArt` | object? | Full cover art media object |
| `videos` | array | Associated video clips |
| `lyricsDTOs` | array | Inline lyrics (empty if fetched via [4.1](#41-get-song-lyrics)) |
| `setlist` | string | Name of the setlist this song belongs to |
| `setlistId` | string | UUID of the parent setlist |
| `playCount` | int | Total play count |
| `videoId` | string? | Primary video UUID |

### Metadata Object

| Field | Type | Description |
|-------|------|-------------|
| `tempoBPM` | int | Tempo in beats per minute |
| `genre` | string | Legacy genre string (prefer `genres` array) |
| `key` | string | Musical key (Camelot notation, e.g., `"2A"`) |
| `energyLevel` | int | Energy level (1–10 scale) |
| `language` | string | Song language |
| `comments` | string? | Additional comments |
| `occasion` | string? | Suggested listening occasion |
| `description` | string? | Detailed song description |
| `writers` | string? | Songwriters |
| `composers` | string? | Composers |
| `featuredArtists` | string? | Featured artists |
| `publishers` | string? | Publishers |
| `foreignTitle` | string? | Title in original language |
| `englishTitle` | string? | English translation of title |

### Cover Art Object

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Media UUID |
| `fileName` | string | Original file name |
| `contentType` | string | MIME type (e.g., `"image/png"`) |
| `description` | string? | Image description |
| `credit` | string? | Art credit attribution |
| `cloudflareId` | string | Cloudflare Image ID |
| `mediaStorageType` | int | Storage type identifier |
| `absolutePath` | string | Relative path on storage |
| `artist` | object? | Artist who created the art |
| `artist.id` | string | Artist UUID |
| `artist.name` | string | Artist display name |
| `artist.socialLink` | string? | Social media link |
| `upvotes` | int | Community upvote count |
| `tagString` | string | Comma-separated image tags (booru-style) |

### Video Object

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Video UUID |
| `songId` | string | Parent song UUID |
| `songTitle` | string | Song title |
| `name` | string | Video display name |
| `description` | string? | Video description |
| `contentType` | string | MIME type |
| `absolutePath` | string | Video storage path |
| `url` | string | Embeddable player URL |
| `videoType` | int | Video type identifier |
| `cloudflareId` | string? | Cloudflare Stream ID |
| `createdBy` | string | Uploader username |
| `thumbnailUrl` | string | Video thumbnail URL |
| `duration` | int | Video duration in seconds |
| `width` | int | Video width in pixels |
| `height` | int | Video height in pixels |
| `createdDate` | string | ISO 8601 upload timestamp |

> **⚠️ Note:** Unlike the list view ([4.2](#42-search-songs)), this endpoint returns `coverArtists` and `originalArtists` as **object arrays** (with `id` and `name`) instead of plain string arrays. The `coverArt` field is also a **full media object** instead of `null`.

---

## 4.4 Get Song Poll

Fetches community poll/rating data for a specific song.

```
GET https://api.neurokaraoke.com/api/polls/song/{songId}
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `songId` | string | Song UUID |

### Response — `200 OK` — JSON Array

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

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Poll entry UUID |
| `songId` | string | Associated song UUID |
| `songTitle` | string | Song title |
| `date` | string | ISO 8601 timestamp of the poll |
| `totalVotes` | int | Total number of votes |
| `masterpiece` | int | Votes for "Masterpiece" rating |
| `amazing` | int | Votes for "Amazing" rating |
| `good` | int | Votes for "Good" rating |
| `bad` | int | Votes for "Bad" rating |

> **⚠️ Note:** Poll data may be incomplete or return an empty array for many songs, as not all performances have associated polls.
