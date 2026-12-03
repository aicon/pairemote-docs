# HTTP and WebSocket

[Magyar](hu/api.md)

JSON limit on the alarm, device, and automation routers is 64 kb. Times in responses are UTC ISO-8601 with `Z`. Errors are `{ "ok": false, "error": "<code>" }` unless a route adds fields.

Bearer routes want `Authorization: Bearer <access>`. Cookie routes want the admin session and, for writes, `x-csrf-token`.

## Health and static

| Method | Path | Auth | Result |
|---|---|---|---|
| GET | `/api/health` | none | 200 when MQTT is connected and the database file exists, otherwise 503. Body includes `service`, `ok`, `phase` 10, `version`, `controlMode`, `mqtt`, `sqlite`, `cookieSecure`, `ts` |
| GET | `/` | cookie optional | 302 to `/admin` or `/admin-login` |
| GET | `/admin-login` | none | HTML login |
| GET | `/favicon.ico`, `/favicon.png`, `/favicon.svg`, `/favicon-32.png` | none | Icons, cache 86400 seconds |

## `/api/auth`

| Method | Path | Notes |
|---|---|---|
| POST | `/login` | 30 per 15 minutes per IP |
| POST | `/refresh` | 60 per 15 minutes per IP |
| POST | `/logout` | Revokes the presented session |
| GET | `/me` | Bearer or cookie |
| GET | `/csrf` | Authenticated. Sets the CSRF cookie |
| POST | `/change-password` | Auth plus CSRF |

## `/api/admin`

All routes require an admin session and CSRF.

| Method | Path |
|---|---|
| GET, POST | `/users` |
| PUT, DELETE | `/users/:id` |
| POST | `/users/:id/reset-password` |
| POST | `/users/:id/revoke-sessions` |
| GET | `/overview` |
| GET | `/devices` |
| DELETE | `/devices/:id` |
| GET | `/sessions` |
| DELETE | `/sessions/:id` |
| GET | `/events` |
| GET | `/system` |
| POST | `/backup` |

## `/api/alarm`

Auth, password already changed, and `alarm:read` or `alarm:control`.

| Method | Path | Permission | Body |
|---|---|---|---|
| GET | `/status` | read | Live status payload |
| GET | `/partitions` | read | Partition list |
| GET | `/zones` | read | Zone list |
| GET | `/events` | read | Query `limit`, `offset`, `type`, `category`. See [Push and the log](push.md) |
| GET | `/mode` | read | `{ ok, mode }` snapshot |
| POST | `/mode` | control | `{ "mode": "off" \| "house_only" \| "yard_only" \| "full" \| "home" \| "night" }`. 200 confirmed, 503 offline, 409 `partition_busy`, 400 otherwise |
| POST | `/arm` | control | `{ "partition", "mode" }`. Mode is `arm`, `arm_stay`, `arm_sleep`, or `arm_force`. Default mode `arm` |
| POST | `/disarm` | control | `{ "partition" }` |
| GET | `/config` | read | Partitions, zones, allowed topics and commands, `timeoutMs` |
| POST | `/mock-tests` | admin | Runs the runtime mock tests |
| POST | `/mock-timeout` | admin | Only when control mode is `mock` |

## `/api/devices`

Auth and password changed. Paths are on this router, so the public prefix is `/api/devices`.

| Method | Path | Notes |
|---|---|---|
| GET, PUT | `/notification-prefs` | User-level prefs: `alarm`, `arm_disarm`, `trouble`, `offline` |
| GET | `/fcm/status` | `{ ok, fcm }` from `resolveMode` |
| POST | `/fcm/mock-dispatch` | Admin. Body may set `category`, `title`, `body`, `event`, `simulate_unregistered_device_id` |
| POST | `/register` | Requires `fcm_token`. Optional `device_name`, `platform`, `client_device_id` or `device_id`, `android_channel_id` |
| PUT | `/token` | Requires `device_id` and `fcm_token` |
| GET | `/` | Devices of the signed-in user |
| DELETE | `/:id` | Own device only |
| PUT | `/:id/notification-prefs` | Per-device flags. User prefs still win at send time |

## `/api/automation`

Auth and password changed on the whole router.

| Method | Path | Who | Result |
|---|---|---|---|
| GET | `/presence` | `alarm:read` | Aggregate, schedule state, `alarmTimeZone` |
| POST | `/presence` | Bearer plus CSRF plus `alarm:control` | Applies one phone report. Cookie sessions get `presence_mobile_only` |
| PATCH | `/devices/:deviceId` | Admin plus CSRF | Admin may change `enabled` and the name. Phone auto flags are rejected |
| DELETE | `/devices/:deviceId` | Admin plus CSRF | Removes the presence row |
| GET | `/schedules` | `alarm:read` | Rules, active binding, zone |
| POST | `/schedules` | CSRF plus `alarm:control` | 201 and the rule. Origin `gui` for a cookie, `phone` for a bearer |
| PUT | `/schedules/:id` | CSRF plus control | Updated rule |
| DELETE | `/schedules/:id` | CSRF plus control | `{ ok, id }` |
| GET | `/events` | `alarm:read` | Automation log. Query `limit`, `offset`, `source` |

Presence error codes and HTTP status are the `HTTP_STATUS` map in `automation/api.js`. Unknown short codes are 400. Codes that contain a space are 500.

The presence body needs `eventId` (or `event_id`), `deviceId` equal to the JWT `did`, and `eventType`. Status, when present, is `home` or `away`. Source, when present, is `geofence`, `wifi`, or `both`. Permission is `granted`, `denied`, or `unknown`. Optional booleans: `presenceActive`, `autoArmEnabled`, `autoDisarmEnabled`, and their snake_case twins.

A schedule body needs `name`, `mode` (`night` or `yard`), `startTime`, `endTime`, and `days`.

## WebSocket `/ws/alarm`

Upgrade only. A query string `access_token` or `token` is rejected with reason `token_in_query_forbidden`. The header must be `Authorization: Bearer`. Failure is HTTP 401 (`unauthorized`) or 403 (`account_locked`, `password_change_required`).

On connect the server sends `{ "type": "snapshot", "data": <status> }`, then, when automation tables exist, `{ "type": "state", "kind": "presence" }` and `{ "type": "state", "kind": "schedule" }`.

Client `ping` is answered with `{ "type": "pong", "ts" }`. Client `pong` marks the socket alive. The server sends a WebSocket ping and a JSON ping every `HEARTBEAT_MS`, 25000 ms. A socket that misses a round is terminated.

`arm`, `disarm`, and `command` messages get `{ "type": "error", "error": "control_via_ws_forbidden" }` and the socket is closed with 4403. Control is HTTP only.

Later broadcasts are `{ "type": "state", "kind", "data", "ts" }` and `{ "type": "event", "data", "ts" }`. Automation rows include `event` (`automation.command_requested`, `automation.command_sent`, `automation.command_failed`, `automation.panel_confirmed`, `automation.skipped`), `eventId`, `source` (`presence`, `timer`, `manual`), `deviceId`, `action`, `mode`, `result`, and `skipReason`.

An expiry sweep closes sockets whose user session is no longer valid. `disconnectUser` closes with 4403 and reason `session_revoked`.
