# Prioritás

[English](../priority.md)

Három író hívhatja a `setOperatingMode` függvényt. Nincs közös sorobjektumuk, de a `presenceEngine.js` és az `scheduleEngine.js` szabályai ezt a sorrendet adják.

## Kézi

Egy ember, a telefonon vagy egy kezelőn, amelyet a PAI visszajelez, beállítja a megfigyelt módot. Az időzítő nem indul, hacsak ez a mód nem `off`. Az időzítő nem fejez be, hacsak a központ még abban a módban van, amelyet az időzítő kötött. A kezelőváltás a véget `panel_mode_changed` okkal hagyja ki.

A `mode_transition_ok` akkor íródik, amikor az `observeMode` illeszkedik a parancsra, beleértve az away-család `ARMING_AWAY` állapotát. Ez a módgombok gyors igazolása. Nem a jelenléti bemondás eseménye.

## Jelenlét

A jelenlét csak `decisionEligible` váltásokra lép. Lásd a [Jelenlét](presence.md) fejezetet. A szívverés, az `initial_sync`, az engedélyváltás és a figyelés kapcsolói nem élesítenek.

A távozás azt jelenti, hogy az összesítés `someoneHome` állapotból `allAway` állapotba ment.

- A jelentő telefon `autoArmEnabled` értéke legyen `true`, különben a kihagyás `auto_arm_disabled`.
- Az `already_armed` csak akkor jön vissza, ha a megfigyelt mód már `full`.
- Az `off`, és a `PRESENCE_UPGRADE_MODES` minden módja (`house_only`, `yard_only`, `home`, `night`) motormód `full` és nyilvános mód `armed_away` lesz.
- Ha időzítő-kötés él, a `releaseTimer` igaz, és a kötés `presence_upgrade` okkal elengedődik az élesítés előtt. Az időzítő későbbi vége nem hatástalanítja ezt a teljes élesítést.
- Az `alarm`, az `unknown`, a `mixed` és a `legacy_sleep` értéke `panel_not_disarmed`. Ezek nem emelkednek.

Ha már mindenki távol van, és valaki kikapcsolja a központot, vagy más módot állít, a későbbi szívverések nem teszik vissza a teljes védelmet. Csak egy új `someoneHome` → `allAway` váltás teszi.

Az érkezés azt jelenti, hogy az `allAway` `someoneHome` lett.

- A telefon `autoDisarmEnabled` értéke legyen `true`.
- A megfigyelt `off` értéke `already_disarmed`.
- A `full`, `house_only`, `yard_only`, `home` és `night` (`ARMED_MODES`) `off` módra hatástalanít.
- Minden más `panel_not_armed`.

Elavult vagy hiányzó figyelt telefon esetén a kihagyás `stale_presence`, `permission_denied` (ha egy figyelt telefon `permissionState` értéke `denied`), vagy `no_devices`.

## A jelenléti letelepedés

A `mode_transition_ok` még akkor is megszülethet, amikor a ház élesítés alatt van. A jelenléti bemondás a `waitForAutomationSettle` függvényben vár. A határidő az `AUTOMATION_SETTLE_TIMEOUT_MS`, 120000 ms, a kérdezés az `AUTOMATION_SETTLE_POLL_MS`, 200 ms.

Élesítésnél mindkét `partitionTransitionMark` értéknek `armed_away` kell legyen. Az `arming` nem elég. Hatástalan oldal `disarmed_during_exit` okkal megszakít. Riasztás `alarm` okkal szakít meg. Minden más, nem élesítés alatt álló és nem away jel `settle_lost`. Az időtúllépés `exit_settle_timeout`.

Hatástalanításnál mindkét jelnek `disarmed` kell legyen. Az időtúllépés `disarm_settle_timeout`.

A hiba `automation.command_failed` sort ír, és nem ír `automation.panel_confirmed` sort. A siker `automation.panel_confirmed` sort ír `source: "presence"` értékkel. A Flutter bemondó ezt az eseményt használja. Az időzítőmotor nem várja ezt a szigorúbb letelepedést. Az ő `panel_confirmed` eseménye a szokásos `setOperatingMode` igazolás.

## Időzítő

Az időzítő az utolsó. Csak `off` állapotból indul, csak ha valaki otthon van, és soha nem ír felül kézi vagy jelenléti módot. A vége csak a saját kötését hatástalanítja. A részletek az [Időzítő](schedules.md) fejezetben vannak.

## Teljes védelem otthon módból

A `home` teljesre emelése előbb hatástalanítja a stay házat, mert az SP6000 a stay állapotot nem viszi egyből away-ba. A `yard_only` és a `night` nem kap mindkettőt hatástalanító lépést. A lépéslisták a [Partíciók és módok](modes.md) fejezetben vannak.
