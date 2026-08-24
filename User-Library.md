# User Library

Favorites, personal playlists, uploads, and quotas. Everything on this page requires
`Authorization: Bearer <jwt>` — see [Authentication](Authentication).

Without a token these endpoints answer `401` with the bare string body
`"Attempted to perform an unauthorized operation."`

---

## Favorites

### List favorites

📝 **`GET /api/favorites/type?type={n}`** — Bearer

```http
GET https://api.neurokaraoke.com/api/favorites/type?type=0
Authorization: Bearer <jwt>
```

#### The `type` discriminator

| `type` | Contents |
|---|---|
| `0` | Songs |
| `3` | Playlists |
| `4` | Art / gallery images |

> Every client in this repo hardcodes `type=0`. Types `3` and `4` are real and answer `401`
> (not `400`) without a token, which is how they were confirmed.

#### Response — `200 OK`

Tolerant parsing is required. The body may be a bare array, or an object wrapping one under
`songs`, `items`, `favorites`, or `data`. Individual entries may also be **wrapped**:

```json
[
  {
    "id": "fav-uuid",
    "order": 0,
    "type": 0,
    "song": { /* catalog song object */ }
  }
]
```

If an entry has a `song` key, unwrap it; otherwise treat the entry itself as the song.

### List favorites (alias)

🔍 **`GET /api/user/favorites`** — Bearer

A second favorites listing route. Not used by the clients here; `/api/favorites/type` is the
established path.

### Add / remove a favorite

📝 **`PUT /api/user/favorites/{songId}`** — Bearer — add
📝 **`DELETE /api/user/favorites/{songId}`** — Bearer — remove

```http
PUT https://api.neurokaraoke.com/api/user/favorites/005c9cb9-a671-41b4-afcd-af5e76ade068
Authorization: Bearer <jwt>
Content-Length: 0
```

No body. Any `2xx` is success.

> ⚠️ **`songId` must be the server UUID**, URL-escaped. Passing an audio URL or a locally-minted
> ID silently no-ops — this was a real bug in an earlier desktop port.

---

## Playlists

### List your playlists

📝 **`GET /api/user/playlists`** — Bearer

Returns a JSON array in the same shape as [official setlists](Playlists#official-setlists):
`id`, `name`, `description`, `media`, `mosaicMedia`, `songCount`, `songListDTOs`, `isPublic`.

Unlike `/api/playlist/public`, `songListDTOs` **is** populated here, so one call renders the
whole library.

### Create a playlist

📝 **`POST /api/playlist/save`** — Bearer

```http
POST https://api.neurokaraoke.com/api/playlist/save
Authorization: Bearer <jwt>
Content-Type: application/json

{ "Name": "Late night", "IsPublic": false, "IsSetList": false }
```

> Field names are **PascalCase** here, unlike every response on this API.

#### Response — `200 OK`

The new playlist UUID as a **quoted plain-text string**, not a JSON object:

```
"b4c1d0e2-9f3a-4c6b-8e11-2d7a5f0c9b34"
```

Strip the surrounding quotes.

### Add a song to a playlist

📝 **`PUT /api/user/playlists/{playlistId}?songId={songId}`** — Bearer

```http
PUT https://api.neurokaraoke.com/api/user/playlists/b4c1d0e2-…?songId=005c9cb9-…
Authorization: Bearer <jwt>
Content-Length: 0
```

The song ID travels in the **query string**, not the path or body. No request body.

### Remove a song from a playlist

📝 **`DELETE /api/playlist/{playlistId}/song/{songId}`** — Bearer

```http
DELETE https://api.neurokaraoke.com/api/playlist/b4c1d0e2-…/song/005c9cb9-…
Authorization: Bearer <jwt>
```

> ⚠️ **Note the asymmetry.** Add and remove use different base paths and different HTTP verbs.
> Confirmed against the server's `Allow` headers:
>
> | Path | `Allow` |
> |---|---|
> | `/api/user/playlists/{id}` | `PUT` — add only |
> | `/api/playlist/{id}/song/{songId}` | `DELETE` — remove one song |
> | `/api/playlist/{id}` | `GET, DELETE` — delete the **whole** playlist |

### Delete a playlist

📝 **`DELETE /api/playlist/{playlistId}`** — Bearer

Deletes the entire playlist. Easy to confuse with removing a single song — check you have the
`/song/{songId}` suffix when you meant the latter.

---

## Your uploads

🔍 **`GET /api/user/songs`** — Bearer

Lists songs the authenticated user has uploaded. Community uploads are the entries with
`userUploaded: true` elsewhere in the API, and their audio is served from
`https://idk.neurokaraoke.com/uploads/…` or `https://storage.neurokaraoke.com/user-audio/…`
rather than `/audio/`.

Deleting one is [`DELETE /api/songs/{id}`](Songs#delete-a-song).

---

## Upload limits

📝 **`GET /api/user/upload-limits`** — Bearer

```http
GET https://api.neurokaraoke.com/api/user/upload-limits
Authorization: Bearer <jwt>
```

### Response — `200 OK`

```json
{
  "maxSongs": 50,
  "maxStorageBytes": 524288000,
  "usedStorageBytes": 118293401,
  "currentSongCount": 12,
  "currentPlaylistCount": 4,
  "playlistLimit": 20,
  "songPerPlaylistLimit": 500
}
```

| Field | Type | Description |
|---|---|---|
| `maxSongs` | int | Upload cap |
| `maxStorageBytes` | long | Storage quota in bytes |
| `usedStorageBytes` | long | Storage currently consumed |
| `currentSongCount` | int | Songs uploaded so far |
| `currentPlaylistCount` | int | Playlists owned |
| `playlistLimit` | int | Maximum playlists |
| `songPerPlaylistLimit` | int | Maximum songs in one playlist |

---

## Server-side preferences

🔍 **`GET /api/user/preferences`** — Bearer
🔍 **`PUT /api/user/preferences`** — Bearer

Settings sync across devices. Confirmed live: returns `401` unauthenticated, and `OPTIONS`
reports `Allow: GET, PUT`. No client in this repo implements it, so the payload shape is
undocumented — if you wire it up, please extend this page.

---

## Client reference

| Client | Implementation |
|---|---|
| Android | `data/api/SyncApi.kt`, `data/api/ProfileApi.kt` |
| Desktop (Avalonia) | `Core/Api/FavoritesApi.cs`, `Core/Api/UserPlaylistApi.cs`, `Core/Api/ProfileApi.cs` |
