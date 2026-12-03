# HTTP és WebSocket

[English](../api.md)

A riasztó-, eszköz- és automatizálási routerek JSON-határa 64 kb. A válaszok idői UTC ISO-8601 formátumúak, `Z` végződéssel. A hibák `{ "ok": false, "error": "<kód>" }` alakúak, hacsak egy útvonal nem tesz hozzá mezőket.

A bearer útvonalak `Authorization: Bearer <access>` fejlécet várnak. A sütis útvonalak az admin munkamenetet, írásnál az `x-csrf-token` fejlécet.

## Egészség és statikus

| Metódus | Útvonal | Hitelesítés | Eredmény |
|---|---|---|---|
| GET | `/api/health` | nincs | 200, ha az MQTT kapcsolódik és az adatbázisfájl létezik, különben 503. A body: `service`, `ok`, `phase` 10, `version`, `controlMode`, `mqtt`, `sqlite`, `cookieSecure`, `ts` |
| GET | `/` | süti opcionális | 302 a `/admin` vagy a `/admin-login` útra |
| GET | `/admin-login` | nincs | HTML belépés |
| GET | `/favicon.ico`, `/favicon.png`, `/favicon.svg`, `/favicon-32.png` | nincs | Ikonok, gyorsítótár 86400 másodperc |

## `/api/auth`

| Metódus | Útvonal | Megjegyzés |
|---|---|---|
| POST | `/login` | 30 hívás / 15 perc / IP |
| POST | `/refresh` | 60 hívás / 15 perc / IP |
| POST | `/logout` | Visszavonja a bemutatott munkamenetet |
| GET | `/me` | Bearer vagy süti |
| GET | `/csrf` | Belépve. Beállítja a CSRF-sütit |
| POST | `/change-password` | Hitelesítés plusz CSRF |

## `/api/admin`

Minden útvonal admin munkamenetet és CSRF-et kér.

| Metódus | Útvonal |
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

Hitelesítés, már lecserélt jelszó, és `alarm:read` vagy `alarm:control`.

| Metódus | Útvonal | Jog | Body |
|---|---|---|---|
| GET | `/status` | olvasás | Élő állapot |
| GET | `/partitions` | olvasás | Partíciólista |
| GET | `/zones` | olvasás | Zónalista |
| GET | `/events` | olvasás | `limit`, `offset`, `type`, `category`. Lásd a [Push és napló](push.md) fejezetet |
| GET | `/mode` | olvasás | `{ ok, mode }` pillanatkép |
| POST | `/mode` | vezérlés | `{ "mode": "off" \| "house_only" \| "yard_only" \| "full" \| "home" \| "night" }`. 200 megerősítve, 503 offline, 409 `partition_busy`, különben 400 |
| POST | `/arm` | vezérlés | `{ "partition", "mode" }`. A mód `arm`, `arm_stay`, `arm_sleep` vagy `arm_force`. Alapmód `arm` |
| POST | `/disarm` | vezérlés | `{ "partition" }` |
| GET | `/config` | olvasás | Partíciók, zónák, engedélyezett topicok és parancsok, `timeoutMs` |
| POST | `/mock-tests` | admin | Lefuttatja a runtime mock tesztjeit |
| POST | `/mock-timeout` | admin | Csak `mock` vezérlési módban |

## `/api/devices`

Hitelesítés és lecserélt jelszó. Az útvonalak ezen a routeren vannak, a nyilvános előtag `/api/devices`.

| Metódus | Útvonal | Megjegyzés |
|---|---|---|
| GET, PUT | `/notification-prefs` | Felhasználói preferencia: `alarm`, `arm_disarm`, `trouble`, `offline` |
| GET | `/fcm/status` | `{ ok, fcm }` a `resolveMode` eredménye |
| POST | `/fcm/mock-dispatch` | Admin. A body állíthatja a `category`, `title`, `body`, `event`, `simulate_unregistered_device_id` mezőket |
| POST | `/register` | Kötelező az `fcm_token`. Opcionális: `device_name`, `platform`, `client_device_id` vagy `device_id`, `android_channel_id` |
| PUT | `/token` | Kötelező a `device_id` és az `fcm_token` |
| GET | `/` | A belépett felhasználó eszközei |
| DELETE | `/:id` | Csak a saját eszköz |
| PUT | `/:id/notification-prefs` | Eszközönkénti jelzők. Küldéskor a felhasználói preferencia az erősebb |

## `/api/automation`

Az egész routeren hitelesítés és lecserélt jelszó.

| Metódus | Útvonal | Ki | Eredmény |
|---|---|---|---|
| GET | `/presence` | `alarm:read` | Összesítés, időzítőállapot, `alarmTimeZone` |
| POST | `/presence` | Bearer plusz CSRF plusz `alarm:control` | Egy telefonjelentés. A sütis munkamenet `presence_mobile_only` választ kap |
| PATCH | `/devices/:deviceId` | Admin plusz CSRF | Az admin az `enabled` értéket és a nevet módosíthatja. A telefon automatikus jelzőit a szerver elutasítja |
| DELETE | `/devices/:deviceId` | Admin plusz CSRF | Törli a jelenléti sort |
| GET | `/schedules` | `alarm:read` | Szabályok, aktív kötés, zóna |
| POST | `/schedules` | CSRF plusz `alarm:control` | 201 és a szabály. Eredet `gui` sütinél, `phone` bearernél |
| PUT | `/schedules/:id` | CSRF plusz vezérlés | Frissített szabály |
| DELETE | `/schedules/:id` | CSRF plusz vezérlés | `{ ok, id }` |
| GET | `/events` | `alarm:read` | Automatizálási napló. `limit`, `offset`, `source` |

A jelenléti hibakódok és a HTTP-státusz az `automation/api.js` `HTTP_STATUS` térképe. Az ismeretlen rövid kód 400. A szóközt tartalmazó kód 500.

A jelenléti body kéri az `eventId` (vagy `event_id`) mezőt, a JWT `did` claimjével egyező `deviceId` mezőt, és az `eventType` mezőt. Az állapot, ha van, `home` vagy `away`. A forrás, ha van, `geofence`, `wifi` vagy `both`. Az engedély `granted`, `denied` vagy `unknown`. Opcionális logikai mezők: `presenceActive`, `autoArmEnabled`, `autoDisarmEnabled`, és a snake_case párjaik.

Egy időzítő-body kéri a `name`, `mode` (`night` vagy `yard`), `startTime`, `endTime` és `days` mezőket.

## WebSocket `/ws/alarm`

Csak upgrade. Az `access_token` vagy `token` query-paramétert a szerver `token_in_query_forbidden` okkal utasítja el. A fejléc `Authorization: Bearer` kell legyen. A hiba HTTP 401 (`unauthorized`) vagy 403 (`account_locked`, `password_change_required`).

Csatlakozáskor a szerver `{ "type": "snapshot", "data": <állapot> }` üzenetet küld, majd, ha az automatizálási táblák megvannak, `{ "type": "state", "kind": "presence" }` és `{ "type": "state", "kind": "schedule" }` üzenetet.

A kliens `ping` üzenetére `{ "type": "pong", "ts" }` jön. A kliens `pong` élőnek jelöli a socketet. A szerver `HEARTBEAT_MS`, azaz 25000 ms-onként WebSocket pinget és JSON pinget küld. A kört kihagyó socket megszűnik.

Az `arm`, `disarm` és `command` üzenet `{ "type": "error", "error": "control_via_ws_forbidden" }` választ kap, és a socket 4403 kóddal zárul. A vezérlés csak HTTP.

A későbbi adások `{ "type": "state", "kind", "data", "ts" }` és `{ "type": "event", "data", "ts" }` alakúak. Az automatizálási sorok tartalmazzák az `event` mezőt (`automation.command_requested`, `automation.command_sent`, `automation.command_failed`, `automation.panel_confirmed`, `automation.skipped`), az `eventId`, `source` (`presence`, `timer`, `manual`), `deviceId`, `action`, `mode`, `result` és `skipReason` mezőket.

A lejárat-ellenőrzés bezárja azokat a socketeket, amelyeknek a felhasználói munkamenete már nem érvényes. A `disconnectUser` 4403 kóddal és `session_revoked` okkal zár.
