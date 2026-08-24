# Realtime

Beyond the REST surface, neurokaraoke.com runs four WebSocket services. This page records what
is known about them. **None of it is fully reverse-engineered** — the endpoint URLs and message
schemas are built inside the site's Blazor WebAssembly assemblies, not in the JavaScript shims,
so they are only recoverable by observing live traffic while signed in.

Treat this as a research note, not a specification.

---

## The four services

The website exposes each through a thin JS interop shim over a C# service in the WASM bundle:

| Shim | Service | Purpose | Notes |
|---|---|---|---|
| `chat-ws.js` | `ChatHubService` | Site-wide chat | Backed by a Cloudflare Durable Object |
| `game-chat-ws.js` | `GameChatService` | Chat inside the music quiz / battle royale | |
| `radio-chat-ws.js` | `RadioChatService` | Chat alongside the radio stream | |
| `listen-along-ws.js` | `ListenAlongService` | Synchronised group listening | Keepalive + latency compensation |

All four are plain `new WebSocket(url)` — **not** SignalR, despite the ASP.NET backend — sending
JSON envelope strings in both directions. Authentication travels in the **query string**, not in
a header (browsers cannot set headers on a WebSocket handshake).

Origin is `socket.neurokaraoke.com`; the paths are not published here because they have not been
confirmed.

---

## Listen-along clock sync

The one protocol detail that is documented, because it is load-bearing for playback accuracy:

1. The client sends `{"type":"Ping"}` every **10 seconds**.
2. The server replies `{"type":"Pong"}`.
3. The client measures round-trip time and smooths it with an exponential moving average,
   **α = 0.3**.
4. That smoothed RTT is the offset applied when seeking to the host's playback position.

Without step 3, one slow round trip yanks every listener out of sync.

---

## Game hub

Whether a scheduled multiplayer event is live is exposed over plain HTTP, so you can check
without opening a socket:

✅ **`GET https://socket.neurokaraoke.com/api/gamehub/scheduled/info`**

```json
{ "active": false }
```

See [Radio — Game hub schedule](Radio#game-hub-schedule).

---

## Not data-driven

Two site features look like they might have APIs behind them but do not — they are client-side
renderers:

| Feature | What it actually is |
|---|---|
| Community canvas | `drawingEngine.js` — a WebGL renderer with a canvas fallback, backing a collaborative drawing game. State moves over the chat socket |
| Plasma globe visualiser | `plasmaGlobe.js` — a music-reactive WebGL widget. Purely local, no network |

---

## Implementation notes

If you do build a client:

- `System.Net.WebSockets.ClientWebSocket` (.NET) and OkHttp's `WebSocket` (JVM) both cover this
  with no third-party dependency.
- Reconnect with **exponential backoff** and expose connection state so the UI can show a
  live/reconnecting indicator.
- Round-trip your envelope types through unit tests against recorded fixtures — the shapes are
  unversioned and can change without notice.

No client in this repository implements any of the four sockets.
