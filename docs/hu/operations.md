# Üzemeltetés

[English](../operations.md)

## Szürke térkép

A `readMapsApiKey` üres szöveget talált. A helyi build a `GOOGLE_MAPS_API_KEY` változót nézi, aztán a `misc/google_api_key.txt` fájlt. A GitHub-build a `GOOGLE_MAPS_API_KEY` titkot nézi. A manifest helyőrzője üres szövegnél is bekerül, és a Maps szürke felületet rajzol. A kulcsnak a Google Cloudban engedélyezettnek kell lennie a `com.aicon.pairemote` csomagra és az APK-t aláíró tanúsítványra. A workflow ennek a tanúsítványnak a SHA-256 ujjlenyomatát az `ANDROID_UPLOAD_CERT_SHA256` titokkal veti össze. A Maps SDK számlázása Google Cloud beállítás. Nincs fájlja a tárolóban.

## `EAI_AGAIN`

Az FCM az `oauth2.googleapis.com` címet és az FCM HTTP-végpontot hívja. A `retryTransient` háromszor próbálkozik, 500 ms, aztán 1500 ms várakozással, az [Telepítés](install.md) fejezetben felsorolt `EAI_AGAIN` és a többi kód esetén. A `pairemote` szolgáltatás nem állít `NODE_OPTIONS` értéket, és nem állít `dns:` listát. Ha az ismétlések is elbuknak, a dispatch sor `result` értéke `error`, a `sent` pedig 0. Ez a sor nem jelenik meg a Riasztás fülön.

## A Xiaomi és a Samsung lelövi a folyamatot

A manifest a gyártói biztonsági csomagokat kérdezi, hogy az ellenőrző képernyő megnyithassa őket. A `BOOT_COMPLETED` a tárolt körből újra regisztrálja a geokerítést. A WorkManager tartja a 15 perces szívverést. Egyik sem garancia. Ha a folyamat nincs, a ki nem adott Wi-Fi-váltás olvashatatlan marad. A `WifiPresence` az olvashatatlant bizonytalannak veszi, nem távolnak, ezért a lelőtt folyamat önmagában nem élesíti a központot. A szerver ezután 45 perccel az utolsó `lastPresenceUpdate` után elavul, és az időzítő és a jelenlét is abbahagyja a parancsot, amíg friss otthon vagy távol nem érkezik.

## Vendég vagy gondnok otthon maradt

A `someoneHome` igaz, ha bármely friss figyelt telefon otthon van. Az `allAway` megköveteli, hogy minden figyelt telefon friss és távol legyen. Egy még otthon lévő telefon blokkolja a jelenléti élesítést, és az időzítő „valaki otthon” feltételét igaznak tartja, ezért egy éjszaka vagy udvar szabály a percében még elindulhat, ha a központ `off`. Annak a telefonnak a figyelését kikapcsolni (`presenceActive` hamis) kiveszi a figyelt halmazból. Az admin `enabled` hamis értéke ugyanezt teszi. A bekapcsolt figyelésű, megtagadott helyengedélyű telefon figyelt marad, nem friss, `hasStale` értéket ad, és `permission_denied` okkal blokkolja az automatizálást, ha ez az elavulás oka. A helyhiány miatt rejtett SSID melletti Wi-Fi-otthon a kivétel: friss és otthon maradhat.

## Elavult telefon

Az elavulás 45 perc `lastPresenceUpdate` nélkül, vagy egy figyelt telefon, amely nem friss otthon/távol. A `lastSeen` lehet új, mert egy szívverés nem minősült jelenléti érintésnek. A szívverés nem oldja az elavulási blokkot, hacsak a `lastPresenceUpdate` órát is nem frissíti. A telefon elavulása utáni valódi `presence_transition` értéke `baseline_after_stale`, és nem élesít. A következő váltás, amikor az alapvonal már friss, igen.

## A Riasztás fülön egy sor van

Az a sor egy elküldött riasztási push. Több riasztó zóna több push és több sor, négy másodperc különbséggel vagy másként. A törlő zászlók (`alarm=false`, strobe, silent, audible, memory) nem sorok. Ha egy sor hiányzik, annak a zónának az `fcm_dispatch` sora `sent` 0, vagy 30 másodpercen belül dedupolódott, és be sem került.

## A healthcheck induláskor elbukik

Az indulási ablak 180 másodperc. Az ellenőrzés 200 vagy 503 HTTP-státuszt vár a `/api/health` úttól, írható adatbázist, és `connected: true` értékű `mqtt-status.json` fájlt. A leállt MQTT elbukik akkor is, ha a HTTP 503-at ad. A migráció alatti `database is locked` miatt minden sqlite-hívás `.timeout 5000` és `busy_timeout` 5000 értéket állít. Egy második író boot közben ezt az 5 másodpercet várja, aztán elbukik, ha a zár megmarad.

## Vezérlési mód

A `PAIREMOTE_CONTROL_MODE=mock` a runtime-ban igazol, és nem követel online PAI-t. A `live` a `setOperatingMode` hívást `pai_or_mqtt_offline` okkal utasítja el, hacsak az availability és a `pai_status` is online. Hagyd `mock` értéken, amíg ez nem szándékos.

## Hol vannak a naplók

A konténer stdoutja a Node-RED. Az automatizálási döntések a `GET /api/automation/events` sorai (az `automation.skipped` hordozza a `skipReason` értéket). A központváltozások a `GET /api/admin/events` úton vannak, a telefonnak a `GET /api/alarm/events` úton. Az FCM eredménye az `fcm_dispatch` leírás `sent=` `skipped=` `failed=` mezői.
