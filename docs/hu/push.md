# Push és napló

[English](../push.md)

A `fcm/dispatcher.js` `classifyChange` függvénye az egyetlen térkép egy MQTT-változás és egy telefonos értesítés között.

| Változás | Kategória | Cím | Törzs | Dedup kulcs |
|---|---|---|---|---|
| A zóna `alarm` mezője `true`, `"True"` vagy `1` lesz | `alarm` | `Riasztás` | `{zóna} riasztás`, vagy `Riasztás`, ha a zónakulcs üres | `alarm:{zóna}` |
| A partíció `current_state` értéke `armed` kezdetű, vagy `armed_away`, `armed_home`, `armed_night` | `arm_disarm` | `Élesítve` | `{partíció}: {állapot}` | `arm:{partíció}:{állapot}` |
| A partíció `current_state` értéke `disarmed` | `arm_disarm` | `Hatástalanítva` | `{partíció}: disarmed` | `disarm:{partíció}` |
| A trouble értéke igazzá válik | `trouble` | `Rendszerhiba` | a topic utolsó szegmense | `trouble:{kulcs}` |
| Az interfész offline | `offline` | `Kapcsolat megszakadt` | `PAI/MQTT offline` | `offline` |
| Az interfész online | `offline` | `Kapcsolat helyreállt` | `PAI/MQTT online` | `online` |

Az `arm`, `arm_stay` és `arm_sleep` logikai mezők kimaradnak, mert a `current_state` már lefedi őket. A `current_state=triggered` nem küld riasztási push-t. Az `audible_alarm`, a `silent_alarm`, a `strobe_alarm` és az `alarms_in_memory` sem. A zóna `alarm` mezőjének hamissá válása sem.

A `shouldDedup` eldobja a második, azonos kulcsú szándékot a `DEDUP_MS`, azaz 30000 ms-on belül. A dedupolt szándék a `dispatchPush` előtt tér vissza, ezért nem szúr be `fcm_dispatch` sort.

A `dispatchPush` azokat az eszközöket tölti, amelyeknek van tokenjük. A felhasználói értesítési preferencia erősebb az eszköz `notify_*` oszlopainál. A preferencia kulcsai: `alarm`, `arm_disarm`, `trouble`, `offline`. A Google által `UNREGISTERED` vagy `NOT_FOUND` jelzésű tokent a szerver törli. Az `INVALID_ARGUMENT` nem törli az összes tokent.

Egy `fcm_dispatch` sor az egész küldésre születik, nem telefononként egy. A leírás `{esemény} sent={sent} skipped={skipped} failed={failed}`. A `result` akkor `ok`, ha a `sent` nagyobb 0-nál, `skipped`, ha mindenki ki volt hagyva és senki sem bukott, különben `error`. A metaadat tárolja a `category`, `dedupKey`, `title`, `body`, `recipients`, `sent`, `skipped`, `failed`, `results` mezőket és az FCM-módot. A régebbi sorokból hiányozhat a `body`. A riasztáslista az `alarm:{zóna}` kulcsból építi vissza `{zóna} riasztás` formában.

Az `fcm/client.js` módválasztása a [Telepítés](install.md) fejezetben van. Az FCM-nek küldött Android-csatorna azonosítójának illeszkednie kell a `pairemote_alarm_v` szövegre és utána számjegyekre. Ami ettől eltér, azt a biztonságos alapérték helyettesíti. A DNS-hiba háromszor ismétlődik.

## A telefon naplókategóriái

A `GET /api/alarm/events` fogadja a `limit` (1–100, alapérték 50), `offset`, `type` és `category` paramétereket. A kategóriák: `alarm`, `control`, `zones`, `system`.

A `category=alarm` nem olvassa a `partition_change` és a `zone_change` sorokat. A `listAlarmNotices` azokat az `event_type = fcm_dispatch` sorokat adja, amelyek metaadatának `category` értéke `alarm`, és a `sent` nagyobb 0-nál. Egy elküldött riasztási push egy sor. A telefonnak visszaadott leírás az `alarmNoticeText`: a tárolt cím és törzs `{cím} — {törzs}` formában, ha eltérnek. A telefont el nem ért push (`sent` 0) hiányzik. Az élesítési push hiányzik ebből a kategóriából.

A többi kategória a mobil típus-fehérlistát használja, amelyben nincs `fcm_dispatch`. A `control` az arm, disarm, éles, hatástalan, stay, sleep és control szavakra illeszkedik, és kizárja a `.alarm=` szöveget és a másodlagos riasztászászlókat. A `zones` a zónaszavakra és a beépített zónakulcsokra illeszkedik, miután a control és a régi aktív-riasztás SQL kiesett. A `system` a maradék. A régi `activeAlarmSql` (triggered, vagy `.alarm=true`) csak azért van, hogy ezek az MQTT-sorok ne kerüljenek a control és a zones kategóriába. Nem ez a Riasztás fül.

A telepített alkalmazás az `fcm_dispatch` leírását úgy mutatja, ahogy érkezett. Az `EventFormatter.humanize` ezt a leírást változatlanul adja vissza, hogy az értesítés mondata ne rövidüljön a zóna nevére.
