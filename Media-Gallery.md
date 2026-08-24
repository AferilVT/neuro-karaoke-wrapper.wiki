# Media Gallery

The community fan-art gallery — ~7,900 images with booru-style tags, artist attribution, and
upvotes, served through Cloudflare Images.

> ⚠️ **Cost warning.** Every image is a Cloudflare Images delivery billed to the site operator.
> Paging the whole gallery, or prefetching aggressively, runs up someone else's bill. The desktop
> client deliberately does **not** implement this section for that reason. Cache hard, request
> small page sizes, and prefer the `thumbnail` variant.

---

## Browse the gallery

✅ **`GET /api/media/gallery`**

```
GET https://api.neurokaraoke.com/api/media/gallery?page=1&pageSize=30
```

### Query parameters

| Parameter | Type | Works? | Description |
|---|---|---|---|
| `page` | int | ✅ | **1-based** page index |
| `pageSize` | int | ✅ | Items per page |
| `search` | string | ✅ | Free text over description and artist |
| `tag` | string | ✅ | **Singular.** One tag name, e.g. `1girl` |
| `artistId` | string | ✅ | Art-artist UUID from [`/api/media/artists`](#art-artists) |
| `tags`, `mediaTag`, `isSensitive` | — | ❌ | Silently ignored — `totalCount` does not change |

> Filter names were verified by comparing `totalCount` with and without each parameter. `tag`
> (singular) narrows 7,886 → 5,727 for `1girl`; `tags` (plural) does nothing.

### Response — `200 OK` — [paged envelope](Common-Patterns#pagination)

```json
{
  "items": [
    {
      "id": "aac900ca-9e30-4ac0-8fee-5a9caee4ef58",
      "fileName": "HQeaPhDbwAAm8cI.jpg",
      "contentType": "image/jpeg",
      "description": "https://twitter.com/lukuwo2333/status/2091810713925042288",
      "isAnimated": false,
      "credit": null,
      "cloudflareId": "2ebef11a-1e29-40e7-8d44-ba267e50a900",
      "mediaStorageType": 1,
      "absolutePath": "/WxURxyML82UkE7gY-PiBKw/2ebef11a-1e29-40e7-8d44-ba267e50a900",
      "artist": {
        "id": "01a3ac97-caec-43dd-87f9-a219af698b9e",
        "name": "LEXingXD•ω• (lukuwo2333)",
        "socialLink": "x.com/lukuwo2333",
        "userId": null,
        "arts": null
      },
      "upvotes": 2,
      "tagString": "multiple_girls, 2girls, monochrome, twintails, …",
      "mediaTag": 1,
      "isSensitive": false
    }
  ],
  "totalCount": 7886,
  "page": 1,
  "pageSize": 1
}
```

This is the standard [media object](Common-Patterns#media-object) plus two gallery-only fields:

| Field | Type | Description |
|---|---|---|
| `tagString` | string | **Comma-space separated** tag names. Split on `", "` |
| `mediaTag` | int | Subject enum — see below |
| `isSensitive` | bool | NSFW flag. Respect it |
| `description` | string? | Often the source URL rather than prose |
| `upvotes` | int | Community score |
| `artist` | object? | Art artist. `arts` is `null` here to avoid recursion |

### `mediaTag` values

Same enum as `coverArtists` / soundbite tags:

| Value | Subject |
|---|---|
| `0` | Neuro |
| `1` | Evil |
| `2` | Duet / both |

### Building the image URL

```
https://images.neurokaraoke.com{absolutePath}/thumbnail    ← grids
https://images.neurokaraoke.com{absolutePath}/public       ← full view
```

`absolutePath` already contains the Cloudflare account hash, so do **not** insert it again. See
[Common Patterns](Common-Patterns#cloudflare-images).

---

## Tag cloud

✅ **`GET /api/media/tags`**

```
GET https://api.neurokaraoke.com/api/media/tags
```

Every tag with its image count, sorted descending. Small (~2 KB) and cacheable — ideal for a
filter sidebar.

### Response — `200 OK` — JSON array

```json
[
  { "name": "long_hair", "imageCount": 6631 },
  { "name": "hair_ornament", "imageCount": 5991 },
  { "name": "1girl", "imageCount": 5763 }
]
```

Feed `name` straight into [`?tag=`](#browse-the-gallery).

---

## Art artists

✅ **`GET /api/media/artists`**

```
GET https://api.neurokaraoke.com/api/media/artists
```

> ⚠️ **~7.7 MB response.** There is no pagination, and every artist embeds their **entire**
> `arts` array — the whole gallery, denormalised. Fetch it at most once and cache it, or skip it
> and use [`/api/media/gallery?artistId=`](#browse-the-gallery) instead.

### Response — `200 OK` — JSON array

```json
[
  {
    "id": "9fce7495-89ea-475a-b65f-49c01f8e6ae3",
    "name": "👽 (owo_uou)",
    "socialLink": "x.com/owo_uou",
    "userId": null,
    "arts": [ /* full media objects */ ]
  }
]
```

| Field | Type | Description |
|---|---|---|
| `id` | string | Art-artist UUID — use as `artistId` in the gallery filter |
| `name` | string | Display name, frequently containing emoji |
| `socialLink` | string? | Usually a bare `x.com/handle` with **no scheme** — prepend `https://` |
| `userId` | string? | Linked site account, if the artist has one |
| `arts` | array | Every [media object](Common-Patterns#media-object) by this artist |

`OPTIONS` reports `Allow: GET, POST, PUT, DELETE` — the write verbs are a curator surface.

---

## Single media item

🔍 **`GET /api/media/{mediaId}`** — public read
🔍 **`PUT /api/media/{mediaId}`** — Bearer, curator
🔍 **`DELETE /api/media/{mediaId}`** — Bearer, curator

Fetch or edit one image. `OPTIONS` reports `Allow: GET, PUT, DELETE`. The read presumably returns
a single [media object](Common-Patterns#media-object); no client here calls it.

> `/api/media/gallery`, `/api/media/tags`, and `/api/media/artists` all report the same `Allow`
> header as `/api/media/{id}` because they collide with this route pattern. Their `GET` behaviour
> is verified and distinct; ignore the shared `PUT`/`DELETE` in the `Allow` list for those three.

---

## Favoriting art

Art favorites are [`GET /api/favorites/type?type=4`](User-Library#list-favorites).
