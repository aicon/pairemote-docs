# Authentication

[Magyar](hu/auth.md)

Two sessions exist. The phone uses a bearer access JWT plus a refresh token. The browser admin uses an HttpOnly cookie plus a CSRF cookie. `auth/permissions.js` gives both `admin` and `user` the permissions `alarm:read` and `alarm:control`. Only `admin` also has `admin:users` and `admin:system`.

## Access token

`auth/tokens.js` signs with HS256. The secret is `JWT_SECRET`, or `NODE_RED_CREDENTIAL_SECRET` if the first is empty. Fewer than 32 characters throws. Claims:

| Claim | Meaning |
|---|---|
| `sub` | User id |
| `username` | Username |
| `role` | `admin` or `user` |
| `must_change_password` | Boolean |
| `typ` | Must be `access` |
| `did` | Client device id, only when `signAccessToken` is called with `extra.deviceId` |

`auth/middleware.js` sets `req.clientDeviceId` from `did`. Presence reports compare the body `deviceId` with that claim. A mismatch is `device_forbidden` (HTTP 403). A missing `did` on a presence post is `device_unauthorized` (HTTP 401).

Default access lifetime is `ACCESS_TOKEN_TTL_SEC`, 900 seconds. The phone refreshes when the stored expiry is inside 2 minutes (`TokenStorage.isAccessTokenExpiring`).

## Refresh

`POST /api/auth/refresh` is limited to 60 calls per IP per 15 minutes. The refresh token is an opaque random string. The database stores its SHA-256. Lifetime is `REFRESH_TOKEN_TTL_SEC`, 2592000 seconds (30 days). The response issues a new access token. The Flutter client sends the refresh token in the JSON body, not as a cookie.

## Login lock

`POST /api/auth/login` is limited to 30 calls per IP per 15 minutes (`checkRateLimit`, window 15 minutes). `LOGIN_MAX_FAILED` (default 5) wrong passwords set a lock for `LOGIN_LOCK_MINUTES` (default 15). A locked user cannot open `/ws/alarm` either: the upgrade returns HTTP 403 and reason `account_locked`.

`must_change_password` blocks alarm routes and the WebSocket (`password_change_required`, HTTP 403, WebSocket close-style 4403). `POST /api/auth/change-password` is the way out. It requires the bearer or the cookie and the CSRF token.

## Admin cookie

The cookie name is `ADMIN_SESSION_COOKIE`, default `pairemote_admin_session`. It is `HttpOnly`, `SameSite=Lax`, `Path=/`, with both `Max-Age` and `Expires`. `Secure` is added unless `COOKIE_SECURE` is the string `false`. Lifetime is `WEB_SESSION_TTL_SEC`. The code default is 34560000 seconds (400 days). The host compose writes 43200 seconds when the variable is unset. `touchSession` slides the expiry.

The session row type is `web_admin`. `GET /` redirects to `/admin` when that session belongs to an active admin who does not need a password change and is not locked. Otherwise it redirects to `/admin-login`.

Dashboard HTTP and the Dashboard Socket.IO engine are gated by `auth/dashboardGate.js`. The Node-RED editor is a different login at `/nr-editor`, from `NODE_RED_EDITOR_USER` plus a bcrypt hash or a boot-time plaintext password. If the user or the secret is missing, editor login is fail-closed. The container still starts.

## CSRF

The cookie is `ADMIN_CSRF_COOKIE`, default `pairemote_csrf`. It is not HttpOnly: the dashboard reads it and sends `x-csrf-token`. `GET /api/auth/csrf` issues a token for an already authenticated browser. State-changing admin and automation routes call `requireCsrf`.

Bearer calls from the phone do not use the admin cookie. `POST /api/automation/presence` additionally rejects anything that is not `authVia === "bearer"` with `presence_mobile_only` (HTTP 403), so a browser session cannot post a presence transition.

## Passwords

New passwords are hashed with argon2 (the image installs the native module; `bcryptjs` is present for the Node-RED editor hash). Admin user routes under `/api/admin/users` require an admin session and CSRF: create, update, delete, reset password, revoke sessions. A guard in `auth/adminGuards.js` stops the last admin from disabling or deleting themselves, and stops an admin from resetting their own password or revoking their own session through those peer routes.
