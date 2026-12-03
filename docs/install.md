# Install

[Magyar](hu/install.md)

The image is `ghcr.io/aicon/pairemote_server`. The `dev` tag moves with the `dev` branch. The container listens on port 1880 inside the network. The host compose file does not publish `0.0.0.0:1880`. A commented debug mapping is `127.0.0.1:1880:1880` only.

The live service block is the `pairemote` service in the host file `docker-compose.01.srv.yml`. It `depends_on` the existing `mqtt` service, runs as user `1000:1000`, exposes `1880`, limits memory to 256M, and mounts three host directories: the SQLite directory on `/data`, the Node-RED user directory on `/data-node-red`, and a secrets directory read-only on `/run/secrets`.

`docker/entrypoint.sh` is the container entrypoint. `docker/healthcheck.sh` asks `http://127.0.0.1:$PORT/api/health`, checks that the database file exists and that `schema_migrations` can be read, writes a row into `_healthcheck`, and requires `PAIREMOTE_MQTT_STATUS_FILE` to contain `"connected": true`. The image healthcheck interval is 30 seconds, timeout 10 seconds, start period 180 seconds, 8 retries. The host compose uses the same command with 5 retries.

## Time zone

`TZ` is a real environment variable. The image default in the `Dockerfile` is `Europe/Budapest`. The host compose passes `${TZ}` and refuses to start if it is empty. `.env.example` writes `TZ=Europe/Budapest`.

That value is not hard-coded into the timer. `scheduleTime.alarmTimeZone` uses, in order:

1. The `settings.alarm_timezone` row, if it is a valid IANA name.
2. Else `process.env.TZ`, if that string is a valid IANA name.
3. Else `time.js` `PANEL_TIME_ZONE`, the constant `Europe/Bucharest`.
4. If none of those is a valid IANA name, it throws `invalid_timezone`.

The PAI service in the same host compose sets `TZ: Europe/Bucharest`. The panel MQTT date is interpreted as `Europe/Bucharest` wall time regardless of the container `TZ`. Use one IANA name for the alarm clock. Put it in `settings.alarm_timezone` when the container zone and the panel zone differ. `GMT+2` is not an IANA name and does not win this chain.

## DNS and `NODE_OPTIONS`

`NODE_OPTIONS` is not set in the `Dockerfile`, `docker/entrypoint.sh`, `node-red/settings.js`, or the `pairemote` service. The string `dns-result-order=ipv4first` does not appear in the PaiRemote source.

The `pairemote` service has no `dns:` key. In the same host compose, `nginx` lists `8.8.8.8` then `1.1.1.1`, and `n8n` lists `dns: [8.8.8.8, 1.1.1.1]`. Those keys are not inherited by `pairemote`.

`EAI_AGAIN` is handled in `node-red/lib/fcm/client.js`. `retryTransient` runs the HTTPS call up to 3 times. After a thrown network error it waits 500 ms, then 1500 ms. The recognised codes are `EAI_AGAIN`, `EAI_NODATA`, `ENOTFOUND`, `ETIMEDOUT`, `ECONNRESET`, `ECONNREFUSED`, `EHOSTUNREACH`, `ENETUNREACH`, `EPIPE`, and `EAI_NONAME`. HTTP 4xx and 5xx are not retried.

## SQLite files

`/data/paradox.db` is the default database. WAL mode is set at migration time, so the directory also holds the `-wal` and `-shm` sidecars. Backups go to `/data/backups`. `scripts/backup.sh` uses `sqlite3 .backup`, checks `PRAGMA integrity_check`, and keeps the newest `paradox-*.db` files. `PAIREMOTE_BACKUP_KEEP` wins over `PAIREMOTE_BACKUP_KEEP_DAYS`. Both mean a file count, not an age. The default count is 7. The name `PAIREMOTE_BACKUP_KEEP_DAYS` is historical. `.env.example` says it is not a day count.

## Environment variables

Forty-two names are read or set by the image, the entrypoint, the settings file, or the libraries under `node-red/lib`. Required means the host compose uses `:?err` or the process throws when the value is missing. Optional means the code substitutes a default.

| Name | Required | Default | Role | Value to use |
|---|---|---|---|---|
| `TZ` | Required on the host compose | Image: `Europe/Budapest` | Container zone. Fallback alarm clock when `alarm_timezone` is empty and the value is a valid IANA name | A valid IANA name. `.env.example` uses `Europe/Budapest`. The PAI service in the same compose uses `Europe/Bucharest` |
| `PORT` | Optional | `1880` | Node-RED `uiPort` and the healthcheck URL | `1880` |
| `NODE_RED_USER_DIR` | Optional | `/data-node-red` | Flows, settings copy, MQTT status file directory | `/data-node-red` |
| `NODE_PATH` | Optional | `/opt/pairemote/node_modules:/usr/src/node-red/node_modules` | Where Node loads PaiRemote and Dashboard modules | Leave the image value. The entrypoint prepends `/opt/pairemote/node_modules` again |
| `NODE_RED_CREDENTIAL_SECRET` | Required by the host compose | unset | Node-RED credential encryption. Also accepted as the JWT secret if `JWT_SECRET` is empty, and it must then be at least 32 characters | A long random string, from the host `.env` |
| `NODE_RED_LOG_LEVEL` | Optional | `info` | Node-RED console log level | `info` |
| `PAIREMOTE_VERSION` | Set at image build | `dev` | First version string for `/api/health` and the admin footer | Do not set in compose. The workflow bakes it |
| `PAIREMOTE_IMAGE_TAG` | Optional | unset | Second lookup in `adminOverview.readAppVersion` when `PAIREMOTE_VERSION` is empty | Leave unset |
| `PAIREMOTE_DB_PATH` | Optional | `/data/paradox.db` | SQLite file | `/data/paradox.db` on the data volume |
| `PAIREMOTE_BACKUP_DIR` | Optional | `/data/backups` | Backup directory | `/data/backups` |
| `PAIREMOTE_BACKUP_KEEP` | Optional | unset, then the next variable, then `7` | How many newest `paradox-*.db` files to keep | `7` unless you want a different count |
| `PAIREMOTE_BACKUP_KEEP_DAYS` | Optional | `7` in `.env.example`. Used only when `PAIREMOTE_BACKUP_KEEP` is empty | Same file count. The name says days; the code counts files | Prefer `PAIREMOTE_BACKUP_KEEP`. If you only set this one, an integer of at least 1 |
| `PAIREMOTE_MQTT_CONFIG` | Optional | `/opt/pairemote/config/paradox-mqtt.json` | Topic and layout file baked into the image | The image path, unless you mount another file |
| `PAIREMOTE_MQTT_STATUS_FILE` | Optional | `/data-node-red/mqtt-status.json` | Written by the runtime and required by the healthcheck | Leave the default |
| `PAIREMOTE_MQTT_PROBE_TOPIC` | Optional | `paradox/interface/#` | Topic used by `scripts/mqtt-status.js` | Leave the default |
| `PAIREMOTE_CONTROL_MODE` | Optional | `mock` | `mock` confirms commands in the runtime. `live` also requires PAI and MQTT availability to be online before `setOperatingMode` | `mock` until you deliberately switch. `.env.example` says not to set `live` without an explicit decision |
| `PAIREMOTE_MIGRATIONS_DIR` | Optional | `/opt/pairemote/db/migrations` | SQL migration directory | The image path |
| `MQTT_HOST` | Optional in code, set by compose | `mqtt` | Broker hostname | `mqtt` on the compose network |
| `MQTT_PORT` | Optional | `1883` | Broker port | `1883` |
| `MQTT_USERNAME` | Required by the host compose | unset, which means no username | MQTT username | The broker user |
| `MQTT_PASSWORD` | Required by the host compose | unset | MQTT password | The broker password |
| `ALARM_PARTITIONS` | Optional | empty, then keys from the MQTT config plus built-in names | `id:mqtt_key:display_name[:role]` separated by commas. Role is `house` or `yard` | Empty uses the built-in pair `1:Simi_haz:Ház:house` and `2:Simi_udvar:Udvar:yard` |
| `ALARM_ZONES` | Optional | empty, then the eight built-in zones | `id:mqtt_key:display_name:partition_id[:options]`. Options `stay` and `night_bypass` join with `+` or `\|` | Empty uses the built-in eight zones. `Udvar_sorompo` is the `night_bypass` barrier |
| `JWT_SECRET` | Required by the host compose. The signer throws if this and the credential secret are both shorter than 32 characters | unset | HMAC secret for access tokens, algorithm HS256 | At least 32 random characters |
| `COOKIE_SECURE` | Optional | Image and code default on, unless the value is the string `false` | Adds `Secure` to the admin session cookie and the CSRF cookie. `/api/health` reports the flag only when the value is exactly `true` | `true` behind HTTPS |
| `ACCESS_TOKEN_TTL_SEC` | Optional | `900` (15 minutes) | Access JWT lifetime | `900` |
| `REFRESH_TOKEN_TTL_SEC` | Optional | `2592000` (30 days) | Refresh token lifetime | `2592000` |
| `WEB_SESSION_TTL_SEC` | Optional | Code default `34560000` (400 days). The host compose substitutes `43200` (12 hours) when the variable is absent | Admin cookie `Max-Age`. The store refreshes it on use | Set `34560000` in the host `.env` if you want the code default. An empty compose variable becomes 12 hours |
| `LOGIN_MAX_FAILED` | Optional | `5` | Failed password attempts before the account locks | `5` |
| `LOGIN_LOCK_MINUTES` | Optional | `15` | Lock duration | `15` |
| `ADMIN_SESSION_COOKIE` | Optional | `pairemote_admin_session` | Admin session cookie name | Leave the default |
| `ADMIN_CSRF_COOKIE` | Optional | `pairemote_csrf` | CSRF cookie name. The dashboard reads `pairemote_csrf` from `document.cookie` | Leave the default. A rename also requires a dashboard template change |
| `DASHBOARD_PATH` | Optional | `admin` | Dashboard mount, without slashes. Must match `ui-base.path` in `flows.json` | `admin` |
| `NODE_RED_EDITOR_USER` | Optional | empty | Username for `/nr-editor` | Empty keeps the editor fail-closed |
| `NODE_RED_EDITOR_PASSWORD_HASH` | Optional | empty | bcrypt hash for the editor | Preferred over the plaintext variable |
| `NODE_RED_EDITOR_PASSWORD` | Optional | empty | Plaintext editor password, hashed in memory at boot, not written into settings | Only if you do not have a hash |
| `BOOTSTRAP_ADMIN_USERNAME` | Optional | empty | `scripts/bootstrap-admin.js` creates the first admin when this and the password are set | A username you choose at first boot |
| `BOOTSTRAP_ADMIN_PASSWORD` | Optional | empty | Initial admin password | A long password. The user is then forced to change it by the normal password rules |
| `BOOTSTRAP_ADMIN_NAME` | Optional | `Administrator` | Display name of the bootstrap admin | Any label |
| `BOOTSTRAP_ADMIN_EMAIL` | Optional | null | Email stored for that user | Empty is valid |
| `FCM_MODE` | Optional | empty, which means mock when a service account exists, and disabled when it does not | `live` sends. `mock`, `dry-run`, and `dry_run` do not call Google. `disabled` and `off` do not send | `mock` until the service account is mounted and you set `live` |
| `FIREBASE_SERVICE_ACCOUNT_PATH` | Optional | empty in code. Compose default `/run/secrets/firebase-service-account.json` | JSON key with `client_email`, `private_key`, and `project_id`. Mode `live` without a readable file stays disabled with reason `not_configured` | Mount the file `0400`, owner `1000:1000`. Do not commit it |

Three values are SQLite settings, not environment variables. `presence_stale_minutes` defaults to `45` when the row is missing. `presence_transition_max_age_sec` defaults to `600`. `alarm_timezone` defaults to empty, and the chain above then uses `TZ`.

## Compose example

This is the `pairemote` service as written in the host compose, with no secret values inlined. It expects a service named `mqtt` on the same network and the host `.env` keys from the table.

```yaml
pairemote:
  image: ghcr.io/aicon/pairemote_server:dev
  container_name: ${pname6:?err}-pairemote
  hostname: pairemote
  user: "1000:1000"
  depends_on:
    - mqtt
  expose:
    - "1880"
  environment:
    TZ: ${TZ:?err}
    PORT: "1880"
    MQTT_HOST: mqtt
    MQTT_PORT: "1883"
    MQTT_USERNAME: ${MQTT_USERNAME:?err}
    MQTT_PASSWORD: ${MQTT_PASSWORD:?err}
    NODE_RED_CREDENTIAL_SECRET: ${NODE_RED_CREDENTIAL_SECRET:?err}
    PAIREMOTE_DB_PATH: /data/paradox.db
    PAIREMOTE_BACKUP_DIR: /data/backups
    PAIREMOTE_BACKUP_KEEP_DAYS: ${PAIREMOTE_BACKUP_KEEP_DAYS:-7}
    PAIREMOTE_CONTROL_MODE: ${PAIREMOTE_CONTROL_MODE:-mock}
    PAIREMOTE_MQTT_CONFIG: /opt/pairemote/config/paradox-mqtt.json
    ALARM_PARTITIONS: ${ALARM_PARTITIONS:-}
    ALARM_ZONES: ${ALARM_ZONES:-}
    JWT_SECRET: ${JWT_SECRET:?err}
    COOKIE_SECURE: ${COOKIE_SECURE:-true}
    ACCESS_TOKEN_TTL_SEC: ${ACCESS_TOKEN_TTL_SEC:-900}
    REFRESH_TOKEN_TTL_SEC: ${REFRESH_TOKEN_TTL_SEC:-2592000}
    WEB_SESSION_TTL_SEC: ${WEB_SESSION_TTL_SEC:-43200}
    NODE_RED_EDITOR_USER: ${NODE_RED_EDITOR_USER:-}
    NODE_RED_EDITOR_PASSWORD_HASH: ${NODE_RED_EDITOR_PASSWORD_HASH:-}
    NODE_RED_EDITOR_PASSWORD: ${NODE_RED_EDITOR_PASSWORD:-}
    DASHBOARD_PATH: admin
    NODE_RED_USER_DIR: /data-node-red
    FCM_MODE: ${FCM_MODE:-mock}
    FIREBASE_SERVICE_ACCOUNT_PATH: ${FIREBASE_SERVICE_ACCOUNT_PATH:-/run/secrets/firebase-service-account.json}
  volumes:
    - ${PWD}/${pname6}/paradox/data:/data
    - ${PWD}/${pname6}/paradox/node-red:/data-node-red
    - ${PWD}/${pname6}/paradox/secrets:/run/secrets:ro
  healthcheck:
    test: ["CMD", "/usr/local/bin/pairemote-healthcheck.sh"]
    interval: 30s
    timeout: 10s
    retries: 5
    start_period: 180s
  restart: unless-stopped
```

Start only this service with `docker compose -f docker-compose.01.srv.yml up -d --no-deps pairemote`. The image entrypoint refreshes flows from the image on every start.
