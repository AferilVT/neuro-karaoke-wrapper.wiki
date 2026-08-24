# Soundbites

Short audio clips — catchphrases and stream moments. The largest collection on the API at
**~18,600** items, so page it; do not slurp it.

---

## List soundbites

✅ **`GET /api/soundbites`**

```
GET https://api.neurokaraoke.com/api/soundbites?page=1&pageSize=30
```

No auth.

### Query parameters

| Parameter | Type | Works? | Description |
|---|---|---|---|
| `page` | int | ✅ | **1-based** page index |
| `pageSize` | int | ✅ | Items per page (clients use 30) |
| `search` | string | ✅ | Free text over the title |
| `tag` | int | ❌ | Ignored server-side — filter by `tag` client-side |

> `?search=evil` narrows 18,609 → 9,459. `?tag=1` changes nothing, so speaker filtering must be
> done after fetching. The Android soundbite screen does exactly that.

### Response — `200 OK` — [paged envelope](Common-Patterns#pagination)

```json
{
  "items": [
    {
      "id": "1df874ae-f7a4-4f47-bf10-17bae47634d0",
      "title": "Neuro_That_sucks",
      "comments": null,
      "duration": 2,
      "absolutePath": "soundbites/Neuro/1df874ae-….mp3",
      "tag": 0,
      "audioUrl": "https://storage.neurokaraoke.com/soundbites/Neuro/1df874ae-….mp3",
      "uploadedAt": "2026-08-23T00:00:00",
      "uploadedBy": "rachinova",
      "imageUrl": "https://neurokaraoke.com/cdn-cgi/imagedelivery/WxURxyML82UkE7gY-PiBKw/60dc3bfa-…/512x512",
      "embeddable": true,
      "playCount": 13,
      "downloadCount": 0
    }
  ],
  "totalCount": 18609,
  "page": 1,
  "pageSize": 1
}
```

| Field | Type | Description |
|---|---|---|
| `id` | string | Soundbite UUID |
| `title` | string | Title, **underscore-separated**. Replace `_` with spaces for display |
| `comments` | string? | Submitter notes |
| `duration` | int | Seconds — most are 1–5 |
| `absolutePath` | string | Storage-relative path; the folder mirrors `tag` |
| `tag` | int | Speaker, see below |
| `audioUrl` | string | **Already absolute** — play it directly, no assembly |
| `imageUrl` | string? | **Already absolute** — note it uses the `neurokaraoke.com/cdn-cgi/imagedelivery/…` form, not the `images.` host |
| `uploadedAt` | string? | ISO 8601 |
| `uploadedBy` | string? | Uploader username |
| `embeddable` | bool | Whether the clip may be embedded elsewhere |
| `playCount` | int | Plays |
| `downloadCount` | int | Downloads |

> Unlike almost everything else on this API, `audioUrl` and `imageUrl` arrive fully qualified.
> Do **not** run them through the storage/Cloudflare resolvers.

### `tag` values

| Value | Speaker | Storage folder |
|---|---|---|
| `0` | Neuro | `soundbites/Neuro/` |
| `1` | Evil | `soundbites/Evil/` |
| `2` | Vedal | — |
| `3` | Other | `soundbites/Other/` |

Verified by cross-referencing `tag` against the folder in `absolutePath`. Treat any unexpected
value as `Other`.

---

## Single soundbite

🔍 **`GET /api/soundbites/{id}`**
🔍 **`PUT /api/soundbites/{id}`** — Bearer
🔍 **`DELETE /api/soundbites/{id}`** — Bearer

`OPTIONS` reports `Allow: GET, PUT, DELETE`. Edit/delete are owner or curator surfaces.

---

## Report a play

🔍 **`PUT /api/soundbites/{id}/play`**

Increments `playCount`. `OPTIONS` reports `Allow: PUT` and no auth appears to be required — the
soundbite analogue of [`PUT /api/songs/playCount/{id}`](Songs#report-a-play). No request body.

---

## Client reference

| Client | Implementation |
|---|---|
| Android | `data/api/SoundbiteApi.kt`, `ui/screens/soundbites/SoundbiteScreen.kt` |
| Desktop (Avalonia) | `Core/Api/SoundbiteApi.cs` |
