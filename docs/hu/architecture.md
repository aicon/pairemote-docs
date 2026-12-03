# Architektúra

[English](../architecture.md)

A telefon nem nyitja meg az SP6000-et. A PAI nyitja meg. A PaiRemote Server nem talál ki partícióállapotot: azt az MQTT-szöveget tárolja, amit a PAI már közzétett, és eldönti, mit jelent a szöveg.

## Egy állapotváltozás

1. Az SP6000 megváltoztat egy partíciót vagy egy zónát.
2. A PAI MQTT-t publikál. A `PaiRemoteRuntime` a `node-red/lib/runtime.js` fájlban a `MQTT_HOST`:`MQTT_PORT` címre csatlakozik (a kép alapértéke `mqtt`:`1883`), és a `PAIREMOTE_MQTT_CONFIG` térképet használja (a kép alapértéke `/opt/pairemote/config/paradox-mqtt.json`).
3. A runtime frissíti a memóriát, és sort ír az `events` táblába. A telefonnak látható típusok: `partition_change`, `zone_change`, `trouble_change`, `interface_change`, `events_raw`, `control_attempt`, `control_result`, `control_rejected`.
4. Ami nem az első szinkron, az a `fcm/dispatcher.js` `onRuntimeChange` függvényébe megy. A `classifyChange` szándékot vagy nullát ad. Az egyetlen riasztási szándék az, amikor egy zóna `alarm` mezője `true`, `"True"` vagy `1` lesz.
5. A runtime az `alarm/hub.js` eseményét küldi. Az `alarm/wsServer.js` csak azoknak a socketeknek adja tovább, amelyeknek a fejlécútja pontosan `/ws/alarm`. A Dashboard Socket.IO és a Node-RED szerkesztő upgrade-je érintetlen marad.
6. A Flutter alkalmazás megjeleníti a pillanatképet, és hívja a `/api/alarm`, `/api/devices` és `/api/automation` útvonalakat.

A vezérlés fordított irány. A `POST /api/alarm/mode` a `runtime.setOperatingMode` függvényt hívja. A `POST /api/alarm/arm` és a `POST /api/alarm/disarm` a `submitCommand` függvényt. Mindkettő MQTT-t publikál. A runtime megvárja, amíg a PAI visszaigazoló állapotot küld.

## A konténer belseje

A `Dockerfile` a `nodered/node-red:4.0.9` képből indul, és hozzáadja az `sqlite`, `curl`, `bash` csomagokat, valamint az `argon2` fordításához kellő Alpine-csomagokat. A `docker/entrypoint.sh` a `settings.js`, a `flows.json` és a saját node-ok másolatát a `NODE_RED_USER_DIR` könyvtárba teszi (alapérték `/data-node-red`). A `flows_cred.json` fájlt nem nyúlja. Lefuttatja a `scripts/migrate.sh` szkriptet, majd egy mentési hurkot: az első mentés körülbelül 120 másodperccel az indulás után, utána 86400 másodpercenként. Maga a Node-RED a báziskép belépőpontjával indul, `--userDir` és `--settings` argumentummal.

A `node-red/settings.js` betölti a runtime-ot, és 1500 ms múlva meghívja a `pairemote.start()` és az `automation/live.js` `startLiveAutomation` függvényét. Az időzítő helyreállítása ebben a bootban fut, az első tick előtt.

A HTTP-t az `auth/api.js` `mountApi` köti a Node-RED HTTP-node-jára. Az admin képernyők FlowFuse Dashboard 2.0 sablonok, a `scripts/gen-dashboard-flows.js` írja őket a `node-red/flows.json` fájlba. Az útvonal a `DASHBOARD_PATH` (alapérték `admin`), felcsatolva `/admin`.

## Ki mit dönt el

| Darab | Eldönti | Nem dönti el |
|---|---|---|
| SP6000, IP150, PAI | A valódi éles állapot, a kilépési késleltetés, a zónariasztás, az MQTT szövege | Fiókok, jelenlét, időzítőszabályok |
| MQTT-broker | A kézbesítés | Az élesítés |
| PaiRemote Server | Felhasználók, eszközök, módmegfigyelés, jelenlét-összesítés, időzítő, FCM, admin felület | A központ firmware-je, a telefon geokerítésének hardvere |
| Flutter alkalmazás | Belépés, képernyők, helyi kör, helyi Wi-Fi nevek, szívverés, bemondás | Hogy több telefon együtt „mindenki elment”-et jelent-e. Ezt a szerver dönti el |

## SQLite

A `scripts/migrate.sh` beállítja a `PRAGMA journal_mode=WAL` és a `PRAGMA foreign_keys=ON` értékeket, majd a `db/migrations` minden új fájlját egyszer alkalmazza, és feljegyzi a `schema_migrations` táblában. A fájl a `PAIREMOTE_DB_PATH`, alapérték `/data/paradox.db`.

A `node-red/lib/db.js` minden `sqlite3` folyamatot `.timeout 5000` és `PRAGMA busy_timeout = 5000` előtaggal indít. A pragma visszhangzott `5000` értékét a null eszközre küldi, hogy ne kerüljön a JSON-eredménybe. Ami együtt kell sikerüljön, az `execTransaction`: egy folyamat, `BEGIN IMMEDIATE`, aztán `COMMIT`. Ha a folyamat elbukik, nincs `COMMIT`.

A tárolt pillanatok UTC ISO-8601 formátumúak, `Z` végződéssel, ezredmásodperc nélkül (`time.js` `nowUtcIso`). A naiv SQLite `YYYY-MM-DD HH:mm:ss` érték UTC-ként olvasódik. A központ órájának felirata a `PANEL_TIME_ZONE` konstans: `Europe/Bucharest`. Ez nem a konténer `TZ` értéke, és nem az időzítő zónája.

## Az automatizálás határa

A telefon otthont vagy távolt jelent. A `presenceStore.applyPhoneReport` elmenti a sort, és beállítja a `decisionEligible` mezőt. Csak egy új `presence_transition` élesíthet vagy kapcsolhat ki, ha az már figyelt és friss telefon valódi otthon/távol váltása. A `presenceEngine.planPresenceCommand` választja a parancsot. A `setOperatingMode` beszél a központtal.

Az `scheduleEngine.js` időzítője csak `off` megfigyelt módból élesít, és csak akkor, ha valaki otthon van, és egyetlen figyelt telefon sem elavult. Áramszünet után `missed_start` kerül a naplóba, és nem indít későn. A kimaradt vége csak akkor kapcsol ki, ha a központ még a kötött módban van.
