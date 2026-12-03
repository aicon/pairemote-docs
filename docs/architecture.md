# Architecture

[Magyar](hu/architecture.md)

The phone never opens the SP6000. PAI does. PaiRemote Server never invents a partition state: it stores the MQTT text PAI already published, then decides what that text means.

## One state change

1. The SP6000 changes a partition or a zone.
2. PAI publishes MQTT. `PaiRemoteRuntime` in `node-red/lib/runtime.js` connects to `MQTT_HOST`:`MQTT_PORT` (image default `mqtt`:`1883`) and uses the topic map in `PAIREMOTE_MQTT_CONFIG` (image default `/opt/pairemote/config/paradox-mqtt.json`).
3. The runtime updates memory and inserts an `events` row. The mobile-visible types are `partition_change`, `zone_change`, `trouble_change`, `interface_change`, `events_raw`, `control_attempt`, `control_result`, and `control_rejected`.
4. A change that is not the initial sync goes to `fcm/dispatcher.js` `onRuntimeChange`. `classifyChange` returns a push intent or null. The only alarm intent is a zone field named `alarm` becoming `true`, `"True"`, or `1`.
5. The runtime emits on `alarm/hub.js`. `alarm/wsServer.js` sends that to sockets whose upgrade path is exactly `/ws/alarm`. Dashboard Socket.IO and the Node-RED editor upgrade are left alone.
6. The Flutter app renders the snapshot and calls `/api/alarm`, `/api/devices`, and `/api/automation`.

Control is the reverse. `POST /api/alarm/mode` calls `runtime.setOperatingMode`. `POST /api/alarm/arm` and `POST /api/alarm/disarm` call `submitCommand`. Both publish MQTT. The runtime waits until PAI echoes a matching state.

## Process inside the container

`Dockerfile` starts from `nodered/node-red:4.0.9`, adds `sqlite`, `curl`, `bash`, and the Alpine packages needed to build `argon2`. `docker/entrypoint.sh` copies `settings.js`, `flows.json`, and the custom nodes into `NODE_RED_USER_DIR` (default `/data-node-red`). It does not touch `flows_cred.json`. It runs `scripts/migrate.sh`, then a backup loop: first backup about 120 seconds after start, then every 86400 seconds. Node-RED itself starts with the base image entrypoint, `--userDir` and `--settings`.

`node-red/settings.js` loads the runtime and, 1500 ms later, calls `pairemote.start()` and `automation/live.js` `startLiveAutomation`. Schedule recovery runs inside that boot, before the first tick.

HTTP is mounted by `auth/api.js` `mountApi` on the Node-RED HTTP node. The admin screens are FlowFuse Dashboard 2.0 templates produced by `scripts/gen-dashboard-flows.js` into `node-red/flows.json`. The dashboard path is `DASHBOARD_PATH` (default `admin`), mounted as `/admin`.

## Who decides what

| Piece | Decides | Does not decide |
|---|---|---|
| SP6000, IP150, PAI | Real arm state, exit delay, zone alarm, MQTT wording | Accounts, presence, timer rules |
| MQTT broker | Delivery | Arming |
| PaiRemote Server | Users, devices, mode observation, presence aggregate, timer, FCM, admin UI | Panel firmware, the phone's geofence hardware |
| Flutter app | Login, screens, local circle, local Wi-Fi names, heartbeat, speech | Whether several phones together mean "everyone left". That is the server |

## SQLite

`scripts/migrate.sh` sets `PRAGMA journal_mode=WAL` and `PRAGMA foreign_keys=ON`, then applies each new file in `db/migrations` once, recorded in `schema_migrations`. The file is `PAIREMOTE_DB_PATH`, default `/data/paradox.db`.

`node-red/lib/db.js` starts every `sqlite3` process with `.timeout 5000` and `PRAGMA busy_timeout = 5000`. The pragma's echoed `5000` is sent to the null device so it does not appear in JSON results. Several statements that must succeed together use `execTransaction`: one process, `BEGIN IMMEDIATE`, then `COMMIT`. If the process fails, there is no `COMMIT`.

Stored instants are UTC ISO-8601 with `Z` and no milliseconds (`time.js` `nowUtcIso`). A naive SQLite `YYYY-MM-DD HH:mm:ss` value is read as UTC. The panel clock label `PANEL_TIME_ZONE` is the constant `Europe/Bucharest`. It is not the container `TZ`, and it is not the timer zone.

## Automation boundary

The phone reports home or away. `presenceStore.applyPhoneReport` stores the row and sets `decisionEligible`. Only a new `presence_transition` that is a real home/away change of a phone that was already monitored and fresh can arm or disarm. `presenceEngine.planPresenceCommand` chooses the command. `setOperatingMode` talks to the panel.

The timer in `scheduleEngine.js` arms only from observed mode `off`, and only when someone is home and no monitored phone is stale. After a power cut it records `missed_start` and does not start late. A missed end disarms only while the panel is still in the bound mode.
