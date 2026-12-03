# Hitelesítés

[English](../auth.md)

Két munkamenet van. A telefon bearer access JWT-t és refresh tokent használ. A böngészős admin HttpOnly sütit és CSRF-sütit használ. Az `auth/permissions.js` az `admin` és a `user` szerepnek is megadja az `alarm:read` és az `alarm:control` jogot. Csak az `admin` kapja még az `admin:users` és az `admin:system` jogot.

## Access token

Az `auth/tokens.js` HS256 algoritmussal ír alá. A titok a `JWT_SECRET`, vagy a `NODE_RED_CREDENTIAL_SECRET`, ha az első üres. 32 karakternél rövidebb érték hibát dob. Claim-ek:

| Claim | Jelentés |
|---|---|
| `sub` | Felhasználóazonosító |
| `username` | Felhasználónév |
| `role` | `admin` vagy `user` |
| `must_change_password` | Logikai érték |
| `typ` | `access` kell legyen |
| `did` | Klienseszköz azonosítója, csak ha a `signAccessToken` az `extra.deviceId` mezővel hívódik |

Az `auth/middleware.js` a `req.clientDeviceId` értékét a `did` claimből tölti. A jelenléti jelentés a body `deviceId` mezőjét ezzel veti össze. Eltérés: `device_forbidden` (HTTP 403). Hiányzó `did` egy jelenléti postnál: `device_unauthorized` (HTTP 401).

Az access élettartam alapértéke az `ACCESS_TOKEN_TTL_SEC`, 900 másodperc. A telefon akkor frissít, ha a tárolt lejárat 2 percen belül van (`TokenStorage.isAccessTokenExpiring`).

## Refresh

A `POST /api/auth/refresh` IP-nként 15 percenként 60 hívás. A refresh token átlátszatlan véletlen szöveg. Az adatbázis a SHA-256 kivonatát tárolja. Az élettartam a `REFRESH_TOKEN_TTL_SEC`, 2592000 másodperc (30 nap). A válasz új access tokent ad. A Flutter-kliens a refresh tokent a JSON-bodyban küldi, nem sütiben.

## Belépési zárolás

A `POST /api/auth/login` IP-nként 15 percenként 30 hívás. A `LOGIN_MAX_FAILED` (alapérték 5) hibás jelszó a `LOGIN_LOCK_MINUTES` (alapérték 15) időre zárol. A zárolt felhasználó a `/ws/alarm` utat sem nyithatja: az upgrade HTTP 403 és `account_locked`.

A `must_change_password` blokkolja a riasztóútvonalakat és a WebSocketet (`password_change_required`, HTTP 403, WebSocket-stílusú 4403). A kiút a `POST /api/auth/change-password`. Bearert vagy sütit és CSRF-tokent kér.

## Admin süti

A süti neve az `ADMIN_SESSION_COOKIE`, alapérték `pairemote_admin_session`. `HttpOnly`, `SameSite=Lax`, `Path=/`, `Max-Age` és `Expires` együtt. A `Secure` hozzáadódik, hacsak a `COOKIE_SECURE` nem a `false` szöveg. Az élettartam a `WEB_SESSION_TTL_SEC`. A kód alapértéke 34560000 másodperc (400 nap). A hoszt compose 43200 másodpercet ír, ha a változó nincs beállítva. A `touchSession` csúsztatja a lejáratot.

A munkamenet típusa `web_admin`. A `GET /` a `/admin` útra visz, ha a munkamenet aktív adminé, akinek nem kell jelszót cserélnie, és nincs zárolva. Különben a `/admin-login` útra visz.

A dashboard HTTP-jét és a Dashboard Socket.IO motorját az `auth/dashboardGate.js` zárja. A Node-RED szerkesztő külön belépés a `/nr-editor` úton, a `NODE_RED_EDITOR_USER` és egy bcrypt hash vagy induláskori nyílt jelszó alapján. Ha a felhasználó vagy a titok hiányzik, a szerkesztő belépése zárva marad. A konténer ettől még elindul.

## CSRF

A süti az `ADMIN_CSRF_COOKIE`, alapérték `pairemote_csrf`. Nem HttpOnly: a dashboard olvassa, és `x-csrf-token` fejlécben küldi. A `GET /api/auth/csrf` tokent ad egy már belépett böngészőnek. Az állapotot módosító admin- és automatizálási útvonalak a `requireCsrf` függvényt hívják.

A telefon bearer hívásai nem használják az admin sütit. A `POST /api/automation/presence` ezen felül elutasít mindent, ami nem `authVia === "bearer"`, `presence_mobile_only` kóddal (HTTP 403). Böngészős munkamenet tehát nem posztolhat jelenlétváltást.

## Jelszavak

Az új jelszavak argon2-vel hash-elődnek (a kép a natív modult telepíti; a `bcryptjs` a Node-RED szerkesztő hashéhez van bent). Az `/api/admin/users` alatti útvonalak admin munkamenetet és CSRF-et kérnek: létrehozás, módosítás, törlés, jelszócsere, munkamenetek visszavonása. Az `auth/adminGuards.js` megakadályozza, hogy az utolsó admin kikapcsolja vagy törölje magát, és hogy egy admin ezeken a társi útvonalakon a saját jelszavát cserélje vagy a saját munkamenetét vonja vissza.
