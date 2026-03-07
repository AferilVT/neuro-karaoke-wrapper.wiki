# Neuro Karaoke API Documentation

Welcome to the **Neuro Karaoke Wrapper** API wiki — a complete reference for all endpoints used by the Neuro Karaoke ecosystem.

## Base URLs

| Name | URL | Purpose |
|------|-----|---------|
| **IDK** | `https://idk.neurokaraoke.com` | Mirror of API server (reduces load on main API) |
| **API** | `https://api.neurokaraoke.com` | Primary API (setlists, stats, artists, lyrics, explore) |
| **Storage** | `https://storage.neurokaraoke.com` | Audio files and images |
| **Image CDN** | `https://images.neurokaraoke.com/{cloudflareId}/public` | Cloudflare Images CDN for cover art |
| **Radio Socket** | `https://socket.neurokaraoke.com` | Radio state, multiplayer quiz, and battle royale |
| **Radio Stream** | `https://radio.twinskaraoke.com` | Icecast audio stream |

## Endpoint Overview

| # | Method | Endpoint | Description |
|---|--------|----------|-------------|
| 1.1 | GET | [`/public/playlist/{id}`](Playlists#11-get-playlist-with-songs) | Get playlist with songs |
| 1.2 | GET | [`/api/playlists`](Playlists#12-get-official-setlists) | List official setlists |
| 1.3 | GET | [`/api/playlist/public`](Playlists#13-get-public-playlists) | List public playlists |
| 2.1 | GET | [`/api/stats/cover-distribution`](Statistics) | Cover distribution stats |
| 3.1 | GET | [`/api/artists`](Artists) | List all artists |
| 4.1 | GET | [`/api/songs/{id}/lyrics`](Songs) | Get synced lyrics |
| 5.1 | GET | [`/api/explore/trendings`](Explore) | Trending songs |
| 6.1 | GET | [`/api/radio/current-state`](Radio#61-get-current-radio-state) | Radio state |
| 6.2 | GET | [`/listen/neuro_21/radio.mp3`](Radio#62-radio-audio-stream) | Radio audio stream |

## Quick Links

- **[Common Patterns](Common-Patterns)** — Image URL resolution, error handling, timeouts
- **[Storage URL Patterns](Common-Patterns#storage-url-patterns)** — Audio, image, and CDN URL construction
