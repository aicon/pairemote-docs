# Telepítés

[English](../install.md)

A kép `ghcr.io/aicon/pairemote_server`. A `dev` címke a `dev` ággal mozog. A konténer a 1880-as porton hallgat a hálózaton belül. A hoszt compose nem publikálja a `0.0.0.0:1880` címet. A kikommentezett hibakereső kötés csak `127.0.0.1:1880:1880`.

Az éles szolgáltatás a `pairemote` blokk a hoszt `docker-compose.01.srv.yml` fájljában. A meglévő `mqtt` szolgáltatástól függ, `1000:1000` felhasználóval fut, a `1880` portot teszi elérhetővé, a memóriát 256M-re korlátozza, és három hosztkönyvtárat csatol: az SQLite könyvtárat a `/data` útra, a Node-RED felhasználói könyvtárat a `/data-node-red` útra, és a titkok könyvtárát csak olvashatóan a `/run/secrets` útra.

A konténer belépőpontja a `docker/entrypoint.sh`. A `docker/healthcheck.sh` a `http://127.0.0.1:$PORT/api/health` címet kéri, ellenőrzi, hogy az adatbázisfájl létezik és a `schema_migrations` olvasható, sort ír a `_healthcheck` táblába, és megköveteli, hogy a `PAIREMOTE_MQTT_STATUS_FILE` tartalmazza a `"connected": true` értéket. A kép healthcheckje 30 másodperces időköz, 10 másodperces timeout, 180 másodperces indulási ablak, 8 újrapróbálás. A hoszt compose ugyanezt a parancsot 5 újrapróbálással használja.

## Időzóna

A `TZ` valódi környezeti változó. A `Dockerfile` alapértéke `Europe/Budapest`. A hoszt compose a `${TZ}` értéket adja át, és nem indul, ha üres. Az `.env.example` ezt írja: `TZ=Europe/Budapest`.

Ez az érték nincs beleégetve az időzítőbe. A `scheduleTime.alarmTimeZone` sorrendje:

1. A `settings.alarm_timezone` sor, ha érvényes IANA-név.
2. Különben a `process.env.TZ`, ha érvényes IANA-név.
3. Különben a `time.js` `PANEL_TIME_ZONE` konstansa, `Europe/Bucharest`.
4. Ha egyik sem érvényes IANA-név, `invalid_timezone` hibát dob.

Ugyanebben a hoszt compose-ban a PAI szolgáltatás `TZ: Europe/Bucharest`. A központ MQTT-dátuma `Europe/Bucharest` fali időként értelmeződik, a konténer `TZ` értékétől függetlenül. Az ébresztőórához egy IANA-nevet használj. Ha a konténer zónája és a központ zónája eltér, azt a `settings.alarm_timezone` sorba írd. A `GMT+2` nem IANA-név, és nem nyer ebben a láncban.

## DNS és a `NODE_OPTIONS`

A `NODE_OPTIONS` nincs beállítva a `Dockerfile`-ban, a `docker/entrypoint.sh` fájlban, a `node-red/settings.js` fájlban, és a `pairemote` szolgáltatásban sem. A `dns-result-order=ipv4first` szöveg nem szerepel a PaiRemote forrásában.

A `pairemote` szolgáltatásnak nincs `dns:` kulcsa. Ugyanebben a hoszt compose-ban az `nginx` először a `8.8.8.8`, aztán az `1.1.1.1` címet sorolja, az `n8n` pedig `dns: [8.8.8.8, 1.1.1.1]`. Ezek a kulcsok nem szállnak át a `pairemote` szolgáltatásra.

Az `EAI_AGAIN` a `node-red/lib/fcm/client.js` fájlban van kezelve. A `retryTransient` legfeljebb 3-szor futtatja a HTTPS-hívást. Eldobott hálózati hiba után 500 ms-ot, aztán 1500 ms-ot vár. A felismert kódok: `EAI_AGAIN`, `EAI_NODATA`, `ENOTFOUND`, `ETIMEDOUT`, `ECONNRESET`, `ECONNREFUSED`, `EHOSTUNREACH`, `ENETUNREACH`, `EPIPE`, `EAI_NONAME`. A HTTP 4xx és 5xx nem ismétlődik.

## SQLite-fájlok

A `/data/paradox.db` az alapértelmezett adatbázis. A WAL mód a migrációnál kapcsol be, ezért a könyvtárban ott vannak a `-wal` és `-shm` kísérőfájlok is. A mentések a `/data/backups` alá kerülnek. A `scripts/backup.sh` a `sqlite3 .backup` parancsot használja, ellenőrzi a `PRAGMA integrity_check` eredményét, és a legújabb `paradox-*.db` fájlokat tartja meg. A `PAIREMOTE_BACKUP_KEEP` erősebb, mint a `PAIREMOTE_BACKUP_KEEP_DAYS`. Mindkettő darabszám, nem életkor. Az alapértelmezett darab 7. A `PAIREMOTE_BACKUP_KEEP_DAYS` név történeti. Az `.env.example` kimondja, hogy ez nem napszám.

## Környezeti változók

Negyvenkét nevet olvas vagy állít a kép, a belépőpont, a settings fájl, vagy a `node-red/lib` alatti kód. A kötelező azt jelenti, hogy a hoszt compose `:?err` jelölést használ, vagy a folyamat hibát dob, ha az érték hiányzik. Az opcionális azt jelenti, hogy a kód helyettesít egy alapértéket.

| Név | Kötelező | Alapérték | Szerep | Használandó érték |
|---|---|---|---|---|
| `TZ` | A hoszt compose-on kötelező | Kép: `Europe/Budapest` | Konténerzóna. Tartalék ébresztő, ha az `alarm_timezone` üres és az érték érvényes IANA-név | Érvényes IANA-név. Az `.env.example` értéke `Europe/Budapest`. Ugyanebben a compose-ban a PAI `Europe/Bucharest` |
| `PORT` | Opcionális | `1880` | A Node-RED `uiPort` és a healthcheck URL | `1880` |
| `NODE_RED_USER_DIR` | Opcionális | `/data-node-red` | Folyamatok, settings-másolat, MQTT-állapotfájl | `/data-node-red` |
| `NODE_PATH` | Opcionális | `/opt/pairemote/node_modules:/usr/src/node-red/node_modules` | Innen tölti a Node a PaiRemote és a Dashboard modulokat | Hagyd a kép értékét. A belépőpont elé teszi még egyszer a `/opt/pairemote/node_modules` útvonalat |
| `NODE_RED_CREDENTIAL_SECRET` | A hoszt compose kötelezi | nincs | A Node-RED hitelesítőtitkok titkosítása. JWT-titok is lehet, ha a `JWT_SECRET` üres; akkor legalább 32 karakter | Hosszú véletlen szöveg a hoszt `.env` fájlból |
| `NODE_RED_LOG_LEVEL` | Opcionális | `info` | Node-RED konzolszint | `info` |
| `PAIREMOTE_VERSION` | A képépítés állítja | `dev` | Az első verziószöveg a `/api/health` és az admin lábléc számára | Ne állítsd a compose-ban. A workflow süti bele |
| `PAIREMOTE_IMAGE_TAG` | Opcionális | nincs | Második keresés az `adminOverview.readAppVersion` függvényben, ha a `PAIREMOTE_VERSION` üres | Hagyd üresen |
| `PAIREMOTE_DB_PATH` | Opcionális | `/data/paradox.db` | SQLite-fájl | `/data/paradox.db` az adatköteten |
| `PAIREMOTE_BACKUP_DIR` | Opcionális | `/data/backups` | Mentési könyvtár | `/data/backups` |
| `PAIREMOTE_BACKUP_KEEP` | Opcionális | üres, aztán a következő változó, aztán `7` | Hány legújabb `paradox-*.db` fájl maradjon | `7`, ha nem kell más darabszám |
| `PAIREMOTE_BACKUP_KEEP_DAYS` | Opcionális | `7` az `.env.example` fájlban. Csak akkor számít, ha a `PAIREMOTE_BACKUP_KEEP` üres | Ugyanaz a darabszám. A név napot mond; a kód fájlt számol | Inkább a `PAIREMOTE_BACKUP_KEEP`. Ha csak ezt állítod, legalább 1 egész szám |
| `PAIREMOTE_MQTT_CONFIG` | Opcionális | `/opt/pairemote/config/paradox-mqtt.json` | A képbe sütött topic- és elrendezésfájl | A kép útvonala, hacsak nem csatolsz más fájlt |
| `PAIREMOTE_MQTT_STATUS_FILE` | Opcionális | `/data-node-red/mqtt-status.json` | A runtime írja, a healthcheck olvassa | Hagyd az alapértéket |
| `PAIREMOTE_MQTT_PROBE_TOPIC` | Opcionális | `paradox/interface/#` | A `scripts/mqtt-status.js` topicja | Hagyd az alapértéket |
| `PAIREMOTE_CONTROL_MODE` | Opcionális | `mock` | A `mock` a runtime-ban igazol. A `live` a `setOperatingMode` előtt online PAI-t és MQTT-elérhetőséget is követel | `mock`, amíg szándékosan nem váltasz. Az `.env.example` szerint a `live` csak külön döntésre |
| `PAIREMOTE_MIGRATIONS_DIR` | Opcionális | `/opt/pairemote/db/migrations` | SQL-migrációk könyvtára | A kép útvonala |
| `MQTT_HOST` | A kódban opcionális, a compose beállítja | `mqtt` | A broker gépneve | `mqtt` a compose-hálózaton |
| `MQTT_PORT` | Opcionális | `1883` | Brokerport | `1883` |
| `MQTT_USERNAME` | A hoszt compose kötelezi | üres, ami felhasználónév nélkülit jelent | MQTT-felhasználó | A broker felhasználója |
| `MQTT_PASSWORD` | A hoszt compose kötelezi | üres | MQTT-jelszó | A broker jelszava |
| `ALARM_PARTITIONS` | Opcionális | üres, aztán az MQTT-konfig kulcsai és a beépített nevek | `id:mqtt_kulcs:megjelenő_név[:szerep]`, vesszővel. A szerep `house` vagy `yard` | Üresen a beépített pár: `1:Simi_haz:Ház:house` és `2:Simi_udvar:Udvar:yard` |
| `ALARM_ZONES` | Opcionális | üres, aztán a nyolc beépített zóna | `id:mqtt_kulcs:megjelenő_név:partíció_id[:opciók]`. A `stay` és a `night_bypass` a `+` vagy a `\|` jellel kapcsolható | Üresen a nyolc beépített zóna. Az `Udvar_sorompo` a `night_bypass` sorompó |
| `JWT_SECRET` | A hoszt compose kötelezi. Az aláíró hibát dob, ha ez és a credential secret is rövidebb 32 karakternél | üres | HMAC-titok az access tokenhez, HS256 | Legalább 32 véletlen karakter |
| `COOKIE_SECURE` | Opcionális | A kép és a kód bekapcsolja, kivéve ha az érték a `false` szöveg | `Secure` jelző az admin sütihez és a CSRF-sütihez. A `/api/health` csak akkor jelzi igaznak, ha az érték pontosan `true` | `true` HTTPS mögött |
| `ACCESS_TOKEN_TTL_SEC` | Opcionális | `900` (15 perc) | Az access JWT élettartama | `900` |
| `REFRESH_TOKEN_TTL_SEC` | Opcionális | `2592000` (30 nap) | A refresh token élettartama | `2592000` |
| `WEB_SESSION_TTL_SEC` | Opcionális | Kódalapérték `34560000` (400 nap). A hoszt compose `43200` (12 óra) értéket helyettesít, ha a változó hiányzik | Az admin süti `Max-Age` értéke. A store használatkor csúsztatja | Állíts `34560000` értéket a hoszt `.env` fájlban, ha a kód alapértékét akarod. Üres compose-változó 12 óra lesz |
| `LOGIN_MAX_FAILED` | Opcionális | `5` | Hibás jelszavak száma a zárolás előtt | `5` |
| `LOGIN_LOCK_MINUTES` | Opcionális | `15` | A zárolás hossza | `15` |
| `ADMIN_SESSION_COOKIE` | Opcionális | `pairemote_admin_session` | Az admin munkamenet sütijének neve | Hagyd az alapértéket |
| `ADMIN_CSRF_COOKIE` | Opcionális | `pairemote_csrf` | A CSRF-süti neve. A dashboard a `document.cookie` alapján a `pairemote_csrf` nevet olvassa | Hagyd az alapértéket. Átnevezéshez a dashboard-sablont is módosítani kell |
| `DASHBOARD_PATH` | Opcionális | `admin` | A dashboard felcsatolása, perjelek nélkül. Egyezzen a `flows.json` `ui-base.path` értékével | `admin` |
| `NODE_RED_EDITOR_USER` | Opcionális | üres | Felhasználónév a `/nr-editor` úthoz | Üresen a szerkesztő bejelentkezése zárva marad |
| `NODE_RED_EDITOR_PASSWORD_HASH` | Opcionális | üres | bcrypt hash a szerkesztőhöz | Ez az előnyben részesített a nyílt szöveggel szemben |
| `NODE_RED_EDITOR_PASSWORD` | Opcionális | üres | Nyílt jelszó, induláskor memóriában hash-elődik, a settingsbe nem kerül | Csak ha nincs hashed |
| `BOOTSTRAP_ADMIN_USERNAME` | Opcionális | üres | A `scripts/bootstrap-admin.js` létrehozza az első admint, ha ez és a jelszó megvan | Az első indításkor választott név |
| `BOOTSTRAP_ADMIN_PASSWORD` | Opcionális | üres | A kezdő admin jelszava | Hosszú jelszó. A felhasználót utána a szokásos szabály kényszeríti a cserére |
| `BOOTSTRAP_ADMIN_NAME` | Opcionális | `Administrator` | A bootstrap admin megjelenő neve | Bármilyen felirat |
| `BOOTSTRAP_ADMIN_EMAIL` | Opcionális | null | Az ehhez a felhasználóhoz tárolt e-mail | Az üres érvényes |
| `FCM_MODE` | Opcionális | üres: mock, ha van szolgáltatásfiók, és disabled, ha nincs | A `live` küld. A `mock`, `dry-run` és `dry_run` nem hívja a Google-t. A `disabled` és az `off` nem küld | `mock`, amíg a szolgáltatásfiók nincs csatolva és nem állítasz `live` értéket |
| `FIREBASE_SERVICE_ACCOUNT_PATH` | Opcionális | A kódban üres. A compose alapértéke `/run/secrets/firebase-service-account.json` | JSON-kulcs `client_email`, `private_key` és `project_id` mezőkkel. `live` olvasható fájl nélkül `not_configured` okkal disabled marad | A fájl `0400`, tulajdonos `1000:1000`. Ne commitold |

Három érték SQLite-beállítás, nem környezeti változó. A `presence_stale_minutes` alapértéke `45`, ha a sor hiányzik. A `presence_transition_max_age_sec` alapértéke `600`. Az `alarm_timezone` alapértéke üres, és a fenti lánc akkor a `TZ` értéket használja.

## Compose-példa

Ez a hoszt compose `pairemote` szolgáltatása, titkok nélkül. Kell hozzá egy `mqtt` nevű szolgáltatás ugyanazon a hálózaton, és a táblázat hoszt `.env` kulcsai.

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

Csak ezt a szolgáltatást így indítsd: `docker compose -f docker-compose.01.srv.yml up -d --no-deps pairemote`. A kép belépőpontja minden induláskor frissíti a folyamatokat a képből.
