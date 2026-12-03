# Partíciók és módok

[English](../modes.md)

A `node-red/lib/alarm/modeEngine.js` két partíciót figyel. A ház és az udvar az `alarmConfig.js` fájlból jön. `ALARM_PARTITIONS` nélkül a ház kulcsa `Simi_haz` (megjelenő név: Ház), az udvar kulcsa `Simi_udvar` (megjelenő név: Udvar). Az éjszakai sorompó a `night_bypass` zóna, alapkulcs `Udvar_sorompo` (megjelenő név: Udvar sorompó). Az éjszaka nem `arm_sleep`. Az éjszaka: a ház hatástalan, az udvar away, és a sorompó ki van hagyva.

## Megfigyelt módok

Az `observeMode` az MQTT-t olvassa. A `canonicalizePartition` a nyers `current_state` és a riasztászászlók alapján képez állapotot.

| Mód | Ház | Udvar | Sorompó |
|---|---|---|---|
| `off` | `DISARMED` | `DISARMED` | nem része az egyezésnek |
| `house_only` | away-család | `DISARMED` | |
| `yard_only` | `DISARMED` | away-család | nincs kihagyva |
| `full` | away-család | away-család | nincs kihagyva |
| `home` | stay-család | `DISARMED` | |
| `night` | `DISARMED` | away-család | ki van hagyva |
| `legacy_sleep` | sleep-család | `DISARMED` | |
| `alarm` | bármelyik oldal `ALARM` | | |
| `unknown` | bármelyik oldal `UNKNOWN`, és a fentiek nem illettek | | |
| `mixed` | minden más kombináció | | |

Az away-család az `ARMING_AWAY` vagy az `ARMED_AWAY`. A 0 másodperces kilépésű udvar `ARMING_AWAY` nélkül ugorhat `ARMED_AWAY` állapotba. A stay-család `ARMING_STAY` vagy `ARMED_STAY`. A sleep-család `ARMING_SLEEP` vagy `ARMED_SLEEP`.

`ALARM` akkor van, ha az `alarm`, `audible_alarm`, `silent_alarm` vagy `strobe_alarm` igaz, vagy a `current_state` tartalmazza az `alarm` szót, vagy `in_alarm`.

A `MODE_LABELS` feliratai: Kikapcsolva, Csak ház, Csak udvar, Teljes védelem, Otthon, Éjszaka, Vegyes, Ismeretlen, RIASZTÁS, és Sleep (nem Éjszaka).

## Parancsok

A `setOperatingMode` ezeket fogadja: `off`, `house_only`, `yard_only`, `full`, `home`, `night`. Elutasítja az `invalid_mode` értéket, `live` vezérlési módban a `pai_or_mqtt_offline` értéket, ha az availability vagy a `pai_status` nem online, és a `partition_busy` értéket, ha a ház vagy az udvar zárolva van.

A parancsok egymás után mennek. A ház és az udvar között nincs plusz szünet. A `modeEngine.js` indítási ablakai:

| Ablak | Ezredmásodperc |
|---|---|
| Élesítés indulása (`ARM_START_TIMEOUT_MS`) | 25000 |
| Hatástalanítás (`DISARM_TIMEOUT_MS`) | 20000 |
| Bypass-várakozás a runtime-ban | 5000, hacsak a `bypassTimeoutMs` nincs megadva |

A befejező ablak az `alarmConfig.js` `FINISH_TIMEOUT_MS` táblája, a `_finishTimeoutForMode` használja:

| Mód | Ezredmásodperc |
|---|---|
| `yard_only` és `night` | 15000 |
| `off`, `house_only`, `full`, `home` és az alapérték | 40000 |

A befejező várakozás az away-családot sikeresnek veszi egy away-parancsnál, ezért a 0 másodperces udvar away-nak számít, ha a központ `ARMING_AWAY` állapotot közöl, még `ARMED_AWAY` előtt. A jelenléti letelepedés várakozása nem ilyen. Az a [Prioritás](priority.md) fejezetben van.

A `partitionSatisfiesCommand` kihagyja a publikálást, ha a partíció már megfelel a parancsnak. Egy már hatástalan partíció újbóli hatástalanítása egyébként időtúllépés lenne.

## Melyik mód mit küld

Az `off` hatástalanítja a házat, hatástalanítja az udvart, majd törli a sorompó kihagyását. Az `observeMode("off")` nem nézi a bypasszt, ezért egy ragadós éjszakai kihagyás különben a teljes kikapcsolás után is bent maradna.

A `house_only` hatástalanítja az udvart, törli a bypasszt, élesíti a házat.

A `yard_only` hatástalanítja a házat, törli a bypasszt, és csak akkor élesíti az udvart, ha a törlés újraélesítést kényszerített, vagy az udvar még nincs az away-családban.

A `home` hatástalanítja az udvart, törli a bypasszt, és `arm_stay` parancsot küld a háznak.

A `night` hatástalanítja a házat, beállítja a sorompó kihagyását, megvárja, hogy a `bypassed` igaz legyen, aztán élesíti az udvart.

A `full` nem hatástalanítja előbb mindkét partíciót. A `planFullTransition` és a `runtime.js` `full` ága:

- `yard_only` állapotból: bypass törlése, ha kell, a ház élesítése, az udvar élesítése csak akkor, ha még nincs away.
- `night` állapotból: a bypass törlése. Ha a központ ezt elutasítja, miközben az udvar éles, a runtime hatástalanítja az udvart, törli a bypasszt, élesíti a házat, és újra élesíti az udvart (`neededRearmYard`).
- `home` vagy `legacy_sleep` állapotból: a ház stay vagy sleep. Az SP6000 ezt a partíciót nem viszi egyből away-ba, ezért a házat előbb hatástalanítja, aztán away-ba élesíti, aztán az udvart élesíti.
- `house_only` állapotból: bypass törlése, ha kell, az udvar élesítése. A ház már away.
- `off` állapotból: bypass törlése, ha kell, a ház élesítése, az udvar élesítése.

A futó `full` ág először törli a bypasszt, aztán a stay vagy sleep házat hatástalanítja, aztán a házat élesíti, aztán az udvart élesíti, hacsak az már away, vagy újra kell élesíteni.

Üresjáratban, és nem éjszaka vagy riasztás közben, a `_maybeHealStickyBarrier` törli azt a bypasszt, amit a kezelő bent hagyott.

## A partíció órája

A `last_toggled_at` csak akkor mozdul, ha a `shouldStampTransition` igaz. Az előző és a következő jelnek is valódi módnak kell lennie, és el kell térniük. A figyelt mezők: `current_state`, `alarm`, `audible_alarm`, `silent_alarm`, `strobe_alarm`. A `ready_status` és a zóna nyitása vagy zárása nem bélyegzi az órát.

A `currentStateMark` a `triggered` értéket és minden `trigger` vagy `alarm` szót tartalmazó állapotot `alarm` jelre képezi. A PAI riasztás közben `current_state=triggered` értéket közöl. E nélkül a későbbi `disarmed` elveszett, és az óra a korábbi élesítés idején maradt. A `ready`, az üres, az `unknown` és a `not_ready` nullát ad, és nem mozgatja az időt.

## Alacsony szintű élesítési útvonal

A `POST /api/alarm/arm` az `arm`, `arm_stay`, `arm_sleep` és `arm_force` módokat fogadja az `all`, `Simi_haz` vagy `Simi_udvar` partíción. A `POST /api/alarm/disarm` a `disarm` parancsot küldi. A nyilvános útvonal mindig `simulate: true` értékkel hívja a `submitCommand` függvényt. `mock` vezérlési módban ez a runtime-ban igazol. Az admin `POST /api/alarm/mock-timeout` az a horog, amely `simulate: false` értéket ad, és csak akkor, ha a `PAIREMOTE_CONTROL_MODE` értéke `mock`.
