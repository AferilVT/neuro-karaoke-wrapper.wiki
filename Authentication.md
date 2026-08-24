# Authentication

Every authenticated endpoint takes the same credential: a **NeuroKaraoke JWT** in an
`Authorization: Bearer <jwt>` header. There are four independent ways to obtain one.

| Flow | Best for | Entry point |
|---|---|---|
| [Discord OAuth2 + PKCE](#discord-oauth2--pkce) | Phone / desktop apps that can open a browser | `POST /api/auth/discord-token` |
| [Username + password](#usernamepassword-login) | Anything, including headless | `POST /api/auth/login` |
| [QR device login](#qr-device-login) | TV / set-top boxes with no keyboard | `POST /api/auth/qr-session` |
| [Pairing code](#pairing-code-device-linking) | Linking a second device from a signed-in one | `POST /api/auth/pairing-code` |

All `/api/auth/*` routes answer on both `https://idk.neurokaraoke.com` and
`https://api.neurokaraoke.com`. The clients in this repo use **IDK**.

---

## The JWT

The token is an ASP.NET Core JWT. Its payload uses the long-form XML schema claim URIs:

```json
{
  "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier": "1234567890",
  "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name": "someuser",
  "urn:discord:avatar": "a1b2c3d4e5f6",
  "exp": 1790000000
}
```

| Claim | Meaning |
|---|---|
| `…/claims/nameidentifier` | User ID (the Discord snowflake, for Discord-linked accounts) |
| `…/claims/name` | Username |
| `urn:discord:avatar` | Discord avatar hash, may be absent |
| `exp` | Expiry, Unix seconds |

Decode it with URL-safe Base64 **without padding**. There is no refresh endpoint —
`/api/auth/refresh` does not exist. When the token expires, re-run a login flow.

### Guest identity

Unauthenticated clients can still be counted: send `x-guest-id: <uuid>` instead of a bearer
token. Only [`PUT /api/songs/playCount/{id}`](Songs#report-a-play) is known to honour it.

---

## Discord OAuth2 + PKCE

Three legs. Legs 1 and 3 are Discord's; only leg 2 is NeuroKaraoke's.

### 1. Authorize (browser)

```
GET https://discord.com/oauth2/authorize
      ?client_id=<your app id>
      &redirect_uri=<your scheme>://auth
      &response_type=code
      &scope=identify
      &code_challenge=<S256(verifier)>
      &code_challenge_method=S256
```

The Android client registers `neurokaraoke://auth` and also accepts an
`https://neurokaraoke.com/app-auth` App Link. The verifier is 64 random bytes,
URL-safe Base64, unpadded.

### 2. Exchange the code with Discord

```
POST https://discord.com/api/oauth2/token
Content-Type: application/x-www-form-urlencoded

client_id=<id>&grant_type=authorization_code&code=<code>
&redirect_uri=<uri>&code_verifier=<verifier>
```

No client secret — PKCE replaces it. Returns `{"access_token": "...", ...}`.

### 3. Discord token exchange

🔍 **`POST /api/auth/discord-token`** — host: **IDK**

```http
POST https://idk.neurokaraoke.com/api/auth/discord-token
Content-Type: application/json

{ "accessToken": "<discord access token>" }
```

**Response — `200 OK`.** The body may be either a bare quoted JWT string or an object:

```json
{ "token": "eyJhbGciOi..." }
```

Accept all three shapes: `token`, `accessToken`, or a raw quoted string. If this leg fails,
clients in this repo degrade to Discord-only identity (display name and avatar work, but no
favorites, playlists, or profile).

> Optionally follow up with `GET https://discord.com/api/users/@me` using the **Discord**
> access token for `global_name`, `username`, `discriminator`, and `avatar`.

---

## Username/password login

🔍 **`POST /api/auth/login`** — host: **IDK** (also on API)

```http
POST https://idk.neurokaraoke.com/api/auth/login
Content-Type: application/json

{ "username": "someuser", "password": "hunter2" }
```

**Response — `200 OK`**

```json
{ "token": "eyJhbGciOi..." }
```

Fall back to an `accessToken` field if `token` is absent.

**Response — `401 Unauthorized`**

```json
{ "message": "Invalid username or password." }
```

### Rules

| Rule | Detail |
|---|---|
| Identifier | **Username only.** Email addresses are rejected. |
| Password | Minimum 6 characters. |
| Result | The same JWT the Discord flow produces — interchangeable everywhere. |

## Register

🔍 **`POST /api/auth/register`** — host: **IDK**

Exists and accepts POST. Account creation is intended to happen on the website; the clients in
this repo do not call it.

## Current user

🔍 **`GET /api/auth/me`** — host: **IDK** — Bearer

Returns the profile for the bearer token. Not used by the clients in this repo — decoding the
JWT locally is cheaper. Useful as a token-validity probe.

---

## QR device login

For TVs. The TV renders a QR code; the user scans it with a signed-in phone and approves.

### 1. Open a session

✅ **`POST /api/auth/qr-session`** — host: **API**

```http
POST https://api.neurokaraoke.com/api/auth/qr-session
Content-Length: 0
```

> ⚠️ **You must send a `Content-Length` header**, even with an empty body, or the server
> answers `411 Length Required`. On `HttpURLConnection`:
> `doOutput = true; setFixedLengthStreamingMode(0)`, then open and close the output stream.

**Response — `200 OK`**

```json
{
  "sessionId": "13CE74D6D458C1DD643710BAA9A123E5",
  "approveUrl": "https://api.neurokaraoke.com/auth/qr-approve?sessionId=13CE74D6D458C1DD643710BAA9A123E5",
  "statusStreamUrl": "https://api.neurokaraoke.com/api/Auth/qr-session/13CE74D6D458C1DD643710BAA9A123E5/events",
  "qrCodePayload": "https://api.neurokaraoke.com/auth/qr-approve?sessionId=13CE74D6D458C1DD643710BAA9A123E5",
  "qrCodeImageDataUrl": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAABMQAAATEAQAAAACsS+RX…",
  "expiresAt": "2026-08-24T19:45:24.0462375+00:00"
}
```

| Field | Type | Description |
|---|---|---|
| `sessionId` | string | Poll key. **32 uppercase hex characters, not a UUID** — no dashes |
| `approveUrl` | string | Where the phone approves. Note it is `/auth/qr-approve` on the **API** host |
| `statusStreamUrl` | string | SSE alternative to polling: `/api/Auth/qr-session/{id}/events` |
| `qrCodePayload` | string | The URL encoded in the QR, if you want to render the code yourself |
| `qrCodeImageDataUrl` | string | Ready-to-render PNG data URI — decode the Base64 and show it |
| `expiresAt` | string | ISO 8601 with fractional seconds and a `+00:00` offset. ~5 minutes out |

> Note the capital `A` in `Auth` in `statusStreamUrl`. Routing is case-insensitive, so this only
> matters if you string-compare URLs.

> `expiresAt` has 7 fractional digits, which `SimpleDateFormat` cannot parse on API 24.
> Truncate at the `.` before parsing.

### 2. Poll for approval

✅ **`GET /api/auth/qr-session/{sessionId}`** — host: **API**

```json
{ "status": "pending", "token": null, "expiresAt": "2026-08-24T21:05:00.1234567+00:00" }
```

| `status` | Meaning |
|---|---|
| `pending` | Not approved yet — keep polling |
| `approved` | `token` now holds the JWT |
| `expired` | Session is dead; start a new one |

Poll roughly every 4 seconds, or subscribe to `statusStreamUrl` instead.

---

## Pairing code device linking

Used to move a session from a signed-in phone to a car head unit or TV. Shorter-lived and
single-use.

### 1. Phone: mint a code

📝 **`POST /api/auth/pairing-code`** — host: **IDK** — Bearer

```http
POST https://idk.neurokaraoke.com/api/auth/pairing-code
Authorization: Bearer <jwt>
Content-Type: application/json

{}
```

```json
{ "code": "A1B2C3" }
```

6 characters, expires in **5 minutes**, single use.

### 2. Device: redeem it

📝 **`POST /api/auth/redeem-code`** — host: **IDK** — no auth

```http
POST https://idk.neurokaraoke.com/api/auth/redeem-code
Content-Type: application/json

{ "code": "A1B2C3" }
```

```json
{ "token": "eyJhbGciOi..." }
```

The server deletes the code on success. Any non-2xx means the code was wrong, already used, or
expired — there is no distinguishing error body.

---

## Client reference

| Client | Implementation |
|---|---|
| Android | `data/repository/AuthRepository.kt`, `data/api/SyncApi.kt` |
| Desktop (Avalonia) | `NeuroKaraoke.Core/Api/AuthApi.cs`, `Core/Auth/JwtDecoder.cs` |
