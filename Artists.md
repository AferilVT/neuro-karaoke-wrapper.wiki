# Artists

Original artists — the people whose songs get covered — with editorial biographies.

> ⚠️ **This endpoint is not a complete index.** It returns roughly **30** curated artists, while
> the catalog references hundreds. Use it to *enrich* artists you derived from
> [`GET /api/songs`](Songs#list-the-whole-catalog) `originalArtists[]`, matching on `name`; do
> not use it as the source of truth for which artists exist.

---

## List all artists

✅ **`GET /api/artists`**

```
GET https://api.neurokaraoke.com/api/artists
```

No auth, no pagination.

### Response — `200 OK` — JSON array

```json
[
  {
    "id": "9182eb6d-2ec6-4711-beb0-58b22750d398",
    "name": "Mili",
    "summary": "Mili is a group consisting of Cassie Wei (momocashew) from Canada and …",
    "content": "Mili is a group consisting of Cassie Wei (momocashew) from Canada and …",
    "imagePath": "/media/artist/4lnn0b3j.png",
    "mediaId": null,
    "songListDTOs": null,
    "songCount": 33,
    "newImageBytes": null
  }
]
```

| Field | Type | Description |
|---|---|---|
| `id` | string | Artist UUID — usable as `artistIds` in [`POST /api/songs`](Songs#search--filter-the-catalog) |
| `name` | string | Display name |
| `summary` | string | Biography |
| `content` | string | Long-form bio. In practice identical to `summary` |
| `imagePath` | string | Storage-relative image path |
| `mediaId` | string? | Media reference; usually `null` |
| `songListDTOs` | array? | `null` in the list view |
| `songCount` | int | Songs by this artist in the catalog |
| `newImageBytes` | — | Write-side artifact; always `null` on read. Ignore it |

Clients sort by `songCount` descending for a "most covered" ordering.

### Image URL resolution

`imagePath` is not a Cloudflare Images path — it resolves against **storage**:

| `imagePath` starts with | Resolution |
|---|---|
| `http` | Use as-is |
| `/` | `https://storage.neurokaraoke.com` + path |
| anything else | `https://storage.neurokaraoke.com/` + path |

See [Common Patterns](Common-Patterns#image-url-resolution).

---

## Artist detail

🔍 **`GET /api/artist/{artistId}`** — note the **singular** `artist`

`OPTIONS` reports `Allow: GET, POST`. A malformed ID returns `500` with the plain-text body
`"An unexpected error occurred"` rather than a `404`, so validate the UUID before calling.

Presumably fills in `songListDTOs`, which is `null` in the list view. No client in this repo
uses it — the catalog already provides the grouping.

---

## Art artists are a different thing

Do not confuse `/api/artists` (musicians) with
[`/api/media/artists`](Media-Gallery#art-artists) (fan artists who drew the cover art). They
have different shapes and different ID spaces.

---

## Client reference

| Client | Implementation |
|---|---|
| Android | `NeuroKaraokeApi.fetchArtists`, `data/model/Artist.kt` |
| Desktop (Avalonia) | `Core/Api/ArtistsApi.cs` |
