# Profile & Badges

Gamification layer: XP, levels, and unlockable badges. Requires
`Authorization: Bearer <jwt>`.

---

## Profile + badges

📝 **`GET /api/badge/profile`** — Bearer

One call returns both the profile header and the full badge list, so client apps render the
whole profile screen from it.

```http
GET https://api.neurokaraoke.com/api/badge/profile
Authorization: Bearer <jwt>
```

### Response — `200 OK`

```json
{
  "profile": {
    "displayName": "someuser",
    "avatarUrl": "https://cdn.discordapp.com/avatars/…/a1b2c3.png",
    "level": 14,
    "levelTitle": "Setlist Regular",
    "totalXP": 24310,
    "totalBadges": 60,
    "unlockedBadges": 23,
    "levelProgress": 0.42,
    "xpToNextLevel": 1690
  },
  "badges": [
    {
      "id": "b1",
      "name": "First Listen",
      "description": "Play your first song",
      "rarity": 0,
      "unlocked": true,
      "currentProgress": 1,
      "conditionValue": 1,
      "media": { "absolutePath": "/badges/b1.png" }
    }
  ]
}
```

### `profile` object

| Field | Type | Description |
|---|---|---|
| `displayName` | string | Username |
| `avatarUrl` | string? | Fully qualified avatar URL |
| `level` | int? | Current level |
| `levelTitle` | string? | Flavour title for the level |
| `totalXP` | int? | Lifetime XP |
| `totalBadges` | int? | Badges that exist |
| `unlockedBadges` | int? | Badges earned |
| `levelProgress` | double? | Fraction toward the next level, `0.0`–`1.0` |
| `xpToNextLevel` | int? | XP still needed |

> Every field is nullable and several are omitted entirely for new accounts. Treat `0` and
> "absent" as the same thing — the Android model coerces non-positive values to `null`.

### `badges[]` object

| Field | Type | Description |
|---|---|---|
| `id` | string | Badge ID |
| `name` | string | Badge name |
| `description` | string? | How to earn it |
| `rarity` | int | Rarity tier, `0` = most common |
| `unlocked` | bool | Whether the user has it |
| `currentProgress` | int | Progress toward `conditionValue` |
| `conditionValue` | int | Threshold to unlock |
| `media` | object? | [Media object](Common-Patterns#media-object) for the icon |

### Badge icon URL

Badge art resolves against the **Cloudflare Images** host with a `/public` variant appended —
note that this differs from cover art, which the same clients resolve to `/thumbnail`:

```
https://images.neurokaraoke.com{media.absolutePath}/public
```

If `media.absolutePath` is already absolute (`https://…`), use it unchanged.

---

## All badges

🔍 **`GET /api/badge/all`** — Bearer

The badge catalog independent of any user's progress. `OPTIONS` reports `Allow: GET, POST`;
unauthenticated it answers `500` with the plain-text body `Failed to get badges`, which is how
the route was confirmed.

Since `/api/badge/profile` already returns every badge with progress attached, clients here do
not call this.

> There is also a `POST /api/badge/{id}` route — an admin/award surface, not documented here.

---

## Upload an avatar

🔍 **`POST /api/user/avatar`** — Bearer

Accepts POST only. Presumably a multipart image upload. Not implemented by any client in this
repo; the profile avatar otherwise comes straight from Discord's CDN via the `urn:discord:avatar`
JWT claim.

---

## Client reference

| Client | Implementation |
|---|---|
| Android | `data/api/ProfileApi.kt`, `data/model/ProfileModels.kt` |
| Desktop (Avalonia) | `Core/Api/ProfileApi.cs`, `Core/Models/ProfileModels.cs` |
