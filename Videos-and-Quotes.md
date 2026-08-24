# Videos & Quotes

Two endpoints sharing one video object: the video gallery, and the community quote board where
each quote is backed by a clip.

Both use the `{items, totalCount, page, pageSize}` [paged envelope](Common-Patterns#pagination).

---

## List videos

✅ **`GET /api/videos`**

```
GET https://api.neurokaraoke.com/api/videos?page=1&pageSize=30
```

### Query parameters

| Parameter | Type | Description |
|---|---|---|
| `page` | int | 1-based page index |
| `pageSize` | int | Items per page |
| `startIndex` | int | Offset — accepted as an alternative to `page` |
| `search` | string | Free text over name and description |
| `category` | int | See [categories](#video-categories) |

### Counts by category

Verified live (August 2026):

| `category` | Meaning | `totalCount` |
|---|---|---|
| `0` | Karaoke performances | 1,406 |
| `1` | Clips | 164 |
| `2` | Watchalongs | 3 |

Omitting `category` returns all of them.

### Response — `200 OK`

```json
{
  "items": [
    {
      "songId": null,
      "songTitle": null,
      "id": "00ACC3C9-14B6-4E79-B23B-DCB0DE522F8C",
      "name": "Neuro Watchalong - Shrek",
      "description": "Shrek Watchalong - March 18, 2024. …",
      "contentType": null,
      "absolutePath": "a5f3c938-c3c4-49c0-9940-6fcd79f43e63",
      "url": "https://player.mediadelivery.net/embed/a5f3c938-…?autoplay=false",
      "videoType": 0,
      "cloudflareId": "a5f3c938-c3c4-49c0-9940-6fcd79f43e63",
      "createdBy": null,
      "creatorUserId": null,
      "creatorAvatarUrl": null,
      "thumbnailUrl": "https://vz-26de8a11-dde.b-cdn.net/a5f3c938-…/thumbnail_270da552.jpg",
      "duration": null,
      "width": null, "height": null,
      "createdDate": "2030-04-05T04:22:45.043",
      "isWatchalong": true,
      "category": 2,
      "views": 743,
      "upvotes": 29,
      "commentCount": 0,
      "channelUploadCount": 0,
      "youtubeSourceId": null,
      "b2SourceId": null
    }
  ],
  "totalCount": 3,
  "page": 1,
  "pageSize": 1
}
```

### Video object

| Field | Type | Description |
|---|---|---|
| `id` | string | Video UUID. **Casing is inconsistent** — sometimes upper, sometimes lower. Compare case-insensitively |
| `name` | string | Title |
| `description` | string? | Description |
| `absolutePath` | string | Bunny Stream GUID |
| `url` | string? | Embed player URL, or a direct `play.mp4`. See the playback warning below |
| `thumbnailUrl` | string | Bunny CDN thumbnail |
| `videoType` | int? | Storage/source classification |
| `cloudflareId` | string? | Set for watchalongs; **`null` for karaoke clips** |
| `duration` | int? | Seconds; frequently `null` |
| `width` / `height` | int? | Frequently `null` |
| `createdDate` | string | ISO 8601. Some rows have implausible dates (e.g. year 2030) — do not sort on it blindly |
| `isWatchalong` | bool | Convenience flag mirroring `category == 2` |
| `category` | int | See table above |
| `views` / `upvotes` / `commentCount` | int | Counters |
| `songId` / `songTitle` | string? | Set when the video is tied to a catalog song |
| `youtubeSourceId` / `b2SourceId` | string? | Upstream source references |

### Playing a video

**The `url` field is often stale and 404s** — particularly the `play.mp4` variants. Derive the
HLS manifest from `thumbnailUrl` instead:

```js
const hls = thumbnailUrl.replace(/\/[^/]+$/, "/playlist.m3u8");
// https://vz-26de8a11-dde.b-cdn.net/<guid>/thumbnail.jpg
//   → https://vz-26de8a11-dde.b-cdn.net/<guid>/playlist.m3u8
```

This works for every category. For karaoke clips, where `cloudflareId` is `null`, the Bunny GUID
is only recoverable from `thumbnailUrl`, so this is the sole reliable route.

Catalog songs additionally expose an `hls` field directly — see
[Songs](Songs#list-the-whole-catalog).

---

## Video categories

✅ **`GET /api/videos/categories`**

```
GET https://api.neurokaraoke.com/api/videos/categories
```

```json
[0, 1, 2]
```

A bare array of the valid `category` values. No labels — the mapping in the
[table above](#counts-by-category) was derived by inspecting the contents of each.

---

## Single video

🔍 **`GET /api/video/{videoId}`** — note the **singular** `video`
🔍 **`PUT /api/video/{videoId}`** — Bearer
🔍 **`DELETE /api/video/{videoId}`** — Bearer

`OPTIONS` on `/api/videos/{id}` reports `GET` only, while the singular `/api/video/{id}` reports
`GET, PUT, DELETE`. Both route patterns exist.

`POST /api/videos` also exists — the upload surface.

---

## List quotes

✅ **`GET /api/quotes`**

The community quote board. Each quote pairs a transcript line with a video clip and a source
timestamp.

```
GET https://api.neurokaraoke.com/api/quotes?page=1&pageSize=30
```

### Query parameters

| Parameter | Type | Description |
|---|---|---|
| `page` | int | 1-based page index |
| `pageSize` | int | Items per page |
| `search` | string | Free text over quote text |
| `character` | int | Speaker filter — see below |

### `character` values

| Value | Speaker |
|---|---|
| `0` | Neuro |
| `1` | Evil |
| `2` | Duet / both *(no rows observed)* |
| `3` | Other |

### Response — `200 OK`

```json
{
  "items": [
    {
      "id": "6a3c22c4-472e-4c57-917b-e5908aee0a5b",
      "character": 0,
      "quoteText": "Really looking forward to eating those babies, yummers!",
      "date": "2026-08-19T00:00:00",
      "submitterName": "zetsuboutadakota",
      "upvotes": 4,
      "video": { /* video object */ },
      "sourceUrl": "https://www.youtube.com/watch?v=DomhqHxd3KE&t=1969",
      "reuploadVideoUrl": null,
      "startTime": null,
      "endTime": null,
      "sourceType": 0,
      "uploadedClipUrl": null,
      "approvalStatus": 1,
      "submittedByUserId": null,
      "submittedDate": null,
      "reviewedBy": null,
      "reviewedDate": null,
      "rejectionReason": null
    }
  ],
  "totalCount": 192,
  "page": 1,
  "pageSize": 1
}
```

| Field | Type | Description |
|---|---|---|
| `quoteText` | string | The quote |
| `character` | int | Speaker, see above |
| `date` | string | ISO 8601 date the line was said |
| `submitterName` | string? | Who submitted it |
| `upvotes` | int | Community score |
| `video` | object? | Embedded [video object](#video-object) — the trimmed clip |
| `sourceUrl` | string? | Original source, usually a timestamped YouTube link |
| `startTime` / `endTime` | number? | Clip bounds within the source |
| `sourceType` | int | Source classification |
| `approvalStatus` | int | Moderation state — `1` appears to mean approved |
| `reviewedBy` / `reviewedDate` / `rejectionReason` | — | Moderation trail, `null` on public rows |

The nested `video.url` is a Bunny `play.mp4` here rather than an embed page, and the same
[HLS derivation](#playing-a-video) applies if it 404s.

---

## Single quote

🔍 **`GET /api/quotes/{quoteId}`**
🔍 **`DELETE /api/quotes/{quoteId}`** — Bearer

An unknown ID returns `400` with the bare string `"Quote not found"`.

---

## Client reference

| Client | Implementation |
|---|---|
| Desktop (Avalonia) | `Core/Api/VideosApi.cs`, `Core/Api/QuotesApi.cs`, `Core/Api/PagedFetch.cs` |
| Android | Not implemented |
