# Flutter alkalmazás

[English](../mobile.md)

Az alkalmazás Android, a csomag `com.aicon.pairemote`, a `minSdk` legalább 23, az ABI csak `arm64-v8a`. A `lib/navigation/app_shell.dart` belépés után négy oldalt mutat: `ControlScreen` (Kezelő), `ZonesScreen` (Zónák), `EventsScreen` (Napló), `SettingsScreen` (Beállítások). Akinek jelszót kell cserélnie, csak a `ChangePasswordScreen` képernyőt látja.

Az API-alapcím a `lib/config/app_config.dart` fordítási alapértéke: `https://pairemote.776515.xyz`. Az `AlarmWebSocketService` a `/ws/alarm` útra csatlakozik bearer fejléccel, és 1 másodperctől duplázva, legfeljebb 60 másodpercig újracsatlakozik.

A `LocaleProvider` az `app_language` értéket `system`, `hu`, `en` vagy `de` formában tárolja. A `system` null locale-t ad, és a Flutter a készüléket követi. A beszéd nem ezt az automatikus utat követi. A `ttsLanguageTag` az `en` értéket `en-US` címkére, a `de` értéket `de-DE` címkére, minden más kódot, a `system` értéket is, `hu-HU` címkére képezi.

## Főképernyő, zónák, napló, beállítások

A kezelő a `/api/alarm/mode` pillanatképét és az élő socketet mutatja, és `POST /api/alarm/mode` kérést küld. Az `AlarmService` HTTP-vezérlési határideje 75 másodperc, ami lefedi a szerver 40 másodperces befejező ablakát és a letelepedést.

A zónák a `GET /api/alarm/zones` útról jönnek. A megjelenő nevek a `lib/ui/display_names.dart` térképe (Ház, Udvar, Udvar sorompó, és a többi beépített felirat).

A napló a `GET /api/alarm/events` utat hívja a chip `category` értékével: mind (nincs kategória), `alarm`, `control`, `zones`. A `system` kategória a szerveren létezik. A napló chipjei: Mind, Riasztás, Vezérlés, Zónák. Az üres oldal az üres állapot szövegét mutatja. A további betöltés a szűrt lekérdezés `eventsTotal` értékét használja. Az `fcm_dispatch` szövege úgy jelenik meg, ahogy jött. Lásd a [Push és napló](push.md) fejezetet.

A beállításokban van a fiók, a téma, a nyelv, az értesítéskapcsolók (`PUT /api/devices/notification-prefs`), a jelenléti választások, az otthoni kör, a Wi-Fi lista, az időzítők és a bemondás kapcsolója. Az értesítési csatornákat a `MainActivity` hozza létre. Az alapazonosító `pairemote_alarm`.

## Térképkulcs

Az `android/app/build.gradle.kts` `readMapsApiKey` függvénye a `GOOGLE_MAPS_API_KEY` környezeti változót olvassa. Ha az üres, a `misc/google_api_key.txt` fájlt olvassa, két könyvtárral az Android-projekt felett (`rootProject.file("../../misc/google_api_key.txt")`). A szöveg a manifest `MAPS_API_KEY` helyőrzőjébe kerül, a `com.google.android.geo.API_KEY` metaadatra. Üres kulcsnál a napló `Google Maps API key missing` sort ír, és a térkép üres marad.

A GitHub Actions (`.github/workflows/build-android-apk.yml`) a `secrets.GOOGLE_MAPS_API_KEY` titkot adja ennek a változónak. Ugyanez a workflow a feltöltő keystore SHA-256 ujjlenyomatát a `secrets.ANDROID_UPLOAD_CERT_SHA256` titokkal veti össze. A tároló nem őriz SHA-1 ujjlenyomatot, és nincs benne Google Cloud számlázási fiók. A kulcs korlátozása a `com.aicon.pairemote` csomagra és az APK-t aláíró tanúsítványra, valamint a Maps SDK számlázásának bekapcsolása a Google Cloudban történik, a forrásfán kívül. A helyi release build az `android/key.properties` fájlt használja, ha az megvan, ezért a sideload aláírása egyezik a Play feltöltő kulcsával.

A körszerkesztő a `location_arming_screen.dart`, a `google_maps_flutter` csomaggal. A `HomeGeofence.minRadius` 500. A `HomeGeofence.clampRadius` és a `GeofenceRegistrar` is 500–2000 méterre szorít. Az 500 alatti tárolt sugár 500-ra emelkedik.

## Geokerítés folyamatos GPS-folyam nélkül

A `GeofenceRegistrar` egy geokerítést regisztrál, `home` kérésazonosítóval, a `LocationServices.getGeofencingClient` hívással. A váltások a `GeofenceBroadcastReceiver` vevőhöz érkeznek (`com.aicon.pairemote.action.GEOFENCE_TRANSITION`). Az `ExitCheckBootReceiver` kezeli a `BOOT_COMPLETED` eseményt, és a `GeofenceStore` tárolt köréből újra regisztrál. A store a kört a `pairemote_geofence` preferenciában tartja. Ez a hardveres geokerítés. Nem néhány másodpercenkénti fused-location hívás.

A `ForegroundCircleWatch` külön van. Csak a körszerkesztő nyitva tartása alatt mintavételez, `INTERVAL_MS` 5000 ms-onként, nagy pontossággal, és egy mock fixet `MOCK_HOLD_MS` 30000 ms-ig tart. Nem ez a háttérérzékelő.

## Kilépés-ellenőrzés

A kilépési váltás nem azonnal távol. Az `ExitCheck.kt` állandói:

| Állandó | Érték |
|---|---|
| `EARLIEST_DELAY_MS` | 75000 |
| `CHECKING_WINDOW_MS` | 30000 |
| `RETRY_AFTER_DEADLINE_MS` | 60000 |
| `COOLDOWN_MS` | 180000 |
| `MAX_ACCURACY_METERS` | 100 |

Az `ExitAlarmScheduler` a `com.aicon.pairemote.action.EXIT_CHECK` eseményt küldi, amikor a legkorábbi késleltetés letelt. Az `ExitCheckCoordinator` ezután nagy pontosságú mintákat vesz, legfeljebb `SAMPLE_BUDGET_MS` 8000 ms-ig. A `CircleReading` bizonytalant ad, ha a pontosság 100 méter felett van, vagy nem pozitív. A megerősített kilépés feljegyzi a következő cooldown-t. A sikertelen vagy bizonytalan minta a határidő után újrapróbálható. A telefon nem küld távolt egy még függő kilépésre. A `CombinedPresence` az `exitPending` állapotot nem tekinti otthonnak.

## Wi-Fi

A `WifiPresence` az SSID-listát a készüléken tartja. A manifest nem deklarál `ACCESS_WIFI_STATE` vagy `NEARBY_WIFI_DEVICES` jogot. Android 10-től a csatlakozott SSID rejtett, hacsak a helyengedély meg nincs adva, és a helyszolgáltatás be van kapcsolva. A helyhiány miatt rejtett név megtartja a korábbi otthont. A kikapcsolt Wi-Fi, az ismeretlen hálózat és az üres név bizonytalan, soha nem távol. Az olvasható, elmentett hálózat otthon akkor is, ha nincs helyengedély.

A `ROAM_HOLD_MS` 25000. A társítás elvesztése várakozást indít. A várakozás alatt a követés otthon marad, hogy egy hozzáférési pontok közötti barangolás ne legyen távol. A `WifiHomeList` több nevet tárol, `U+001E` elválasztóval, a `pairemote_wifi` preferenciában.

A `CombinedPresence.combine` magától nem küld semmit. Otthon, ha a geokerítés otthon, vagy a Wi-Fi otthon. Mindkettő otthon esetén a forrás `BOTH`. Távol csak akkor, ha a geokerítés távol, a hely olvasható, nincs függő kilépés, és a Wi-Fi nem otthon. Ismeretlen plusz ismeretlen az ismeretlen. Minden más keverék bizonytalan. A bizonytalan nem kerül postolásra.

## Szívverés és újrapróbálás

Amíg a folyamat él, a `PresencePublisher` 15 percenként Dart-időzítőt futtat. A `PresenceHeartbeatScheduler` egy WorkManager egyedi periodikus munkát is sorba állít, `pairemote-presence-heartbeat` néven, 15 percenként. A WorkManager egy 15 perces kérést Doze alatt 15–20 perc felé halaszthat. A worker szívverést posztol, nem távozást. A natív alapcím a `PresenceHeartbeat.kt` fájlban `https://pairemote.776515.xyz`.

A valódi otthon/távol váltás `presence_transition`. Az első jelentés és az ismételt hely szívverés vagy `initial_sync`. A `PresenceSendCursor.retryDelays` egy sikertelen küldés után 5, 15, 45, 120, majd 300 másodperc. Egy külön egyedi munka, a `pairemote-presence-retry`, üríti a sort. A publisher elutasítja azt a választ, amely `decisionEligible: true` értéket mond, ha a posztolt típus nem `presence_transition` volt.

A szerveren a `lastSeen` ezekre a postokra mozdul. A `lastPresenceUpdate` csak egy friss otthon/távol érintésre mozdul. A publisher által 45 percnek mondott elavulási ablak a szerver beállítása, nem egy időzítő a telefonban.

## Háttér-ellenőrzőlista

A `BackgroundReadiness` olvassa, hogy az alkalmazás figyelmen kívül hagyja-e az akkumulátor-optimalizálást, és meg tudja nyitni a rendszer képernyőit ehhez, az értesítésekhez, és a manifest queries részében deklarált gyártói oldalakhoz: `com.miui.securitycenter`, `com.samsung.android.lool`, `com.samsung.android.sm`. Az alkalmazás ellenőrzőlistája: értesítések, hely a háttérrel együtt, korlátozás nélküli akkumulátor, és a gyártói automatikus indítás, ha a csomag létezik. A Xiaomi ettől még leállíthatja a folyamatot. A ki nem adott Wi-Fi-váltás olvashatatlan, nem távol.

## Időzítők a telefonon

A `SchedulesScreen` és a `ScheduleEditScreen` a szerverlistát szerkeszti. Az űrlap módjai a nyilvános `night` és `yard`. Az éjfélen átnyúló ablak akkor van, ha a vég perce kisebb vagy egyenlő a kezdet percével, ahogy a szerveren. A megjelenített zóna a szerver `alarmTimeZone` értéke. A szerkesztő nem talál ki második zónát a készülékből.

## Beszéd

A kapcsoló az értesítési beállítások alatt van, a `TokenStorage` tárolja, alapból ki van kapcsolva. A `PanelAnnouncer.announce` csak akkor beszél, ha a `shouldSpeakPanelEvent` igaz:

- a kapcsoló be van kapcsolva
- a socket alapvonala kész
- a `source` értéke `presence`
- az esemény `deviceId` értéke ennek a telefonnak a klienseszköz-azonosítója
- az `action` értéke `arm` vagy `disarm`

Az időzítő megerősítése és egy másik telefon jelenléti megerősítése néma. A magyar élesítési mondat: „A riasztórendszer sikeresen élesítve lett, a teljes védelem aktív.” A kikapcsolási mondat: „A riasztórendszer sikeresen ki lett kapcsolva, a védelem hatástalanítva.” Az angol és a német mondatok a `tts_phrases.dart` fájlban vannak. Az eseménynek már `automation.panel_confirmed` típusúnak kell lennie, amelyet a szerver a jelenlétnél csak a 120 másodperces letelepedés után ír.
