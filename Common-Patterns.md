# Common Patterns

Shared conventions and URL construction rules used across all API endpoints.

---

## Storage URL Patterns

### Audio Files

```
https://storage.neurokaraoke.com/audio/{filename}.mp3
```

### Cover Art (derived from audio URL)

```
https://storage.neurokaraoke.com/images/{filename}.jpg
```

Replace `/audio/` with `/images/` and `.mp3` with `.jpg` in the audio URL.

### Cloudflare Images CDN

```
https://images.neurokaraoke.com/{cloudflareId}/public
```

Used by both the main API and the Radio API.

### Versioned Audio URLs

Some audio URLs include version suffixes (e.g., `.v2).mp3`). When deriving cover art URLs, strip the version pattern:

```
Regex: \.v\d+\)?.mp3$ → .jpg
```

---

## Image URL Resolution Priority

When resolving image URLs from API responses, follow this priority order:

1. **`cloudflareId` present** → `https://images.neurokaraoke.com/{cloudflareId}/public`
2. **`absolutePath` starts with `http`** → use as-is
3. **`absolutePath` starts with `/`** → prepend `https://storage.neurokaraoke.com`
4. **Otherwise** → prepend `https://storage.neurokaraoke.com/`
5. **Derive from audio URL** → replace `/audio/` with `/images/` and `.mp3` with `.jpg`

---

## Error Handling

All endpoints return standard HTTP status codes. Non-`200` responses indicate failure. No structured error body is guaranteed.

---

## Timeouts

Recommended timeout values:

| Timeout | Value |
|---------|-------|
| Connect timeout | 10–15 seconds |
| Read timeout | 10–15 seconds |
