# Artists

## 3.1 Get All Artists

Fetches the complete list of original artists.

```
GET https://api.neurokaraoke.com/api/artists
```

### Response — `200 OK` — JSON Array

```json
[
  {
    "id": "artist-uuid",
    "name": "Pinocchio-P",
    "imagePath": "/images/artists/pinocchiop.jpg",
    "songCount": 15,
    "summary": "Japanese Vocaloid producer..."
  }
]
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Artist UUID |
| `name` | string | Artist display name |
| `imagePath` | string | Image path (relative to storage or absolute URL) |
| `songCount` | int | Number of songs by this artist |
| `summary` | string | Brief artist bio/description |

### Image URL Resolution

- If `imagePath` starts with `http` → use as-is
- If it starts with `/` → prepend `https://storage.neurokaraoke.com`
- Otherwise → prepend `https://storage.neurokaraoke.com/`

See [Common Patterns — Image URL Resolution](Common-Patterns#image-url-resolution-priority) for the full priority list.
