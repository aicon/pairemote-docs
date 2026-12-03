# Jelenlét

[English](../presence.md)

A jelenlét telefonok táblája, nem központi mód. A `presenceAggregate.js` négy kérdésre felel: van-e valaki otthon, mindenki távol van-e, elavult-e egy figyelt telefon, és van-e egyáltalán figyelt telefon. Ezeket a logikai értékeket olvassa az időzítő és a jelenléti motor. A telefon magától nem élesít.

## Három jelző

| Mező | Jelentés |
|---|---|
| `enabled` | Admin kapcsoló. A telefon nem állíthatja. Az `enabled` nevű body-mezőt a szerver figyelmen kívül hagyja |
| `presenceActive` | A telefon saját figyelőkapcsolója. A `monitoring_enabled` igazra állítja. A `monitoring_disabled` hamisra. Egy későbbi szívverés, amely még `presenceActive: true` értéket mond, nem kapcsolja vissza |
| `permissionState` | `granted`, `denied` vagy `unknown` |

Az `isMonitored` akkor igaz, ha az `enabled === true` és a `presenceActive === true`. A megtagadott engedély nem veszi ki a telefont a figyelt halmazból.

## Két óra

A `lastSeen` minden elfogadott jelentésre mozdul. A `lastPresenceUpdate` csak a `shouldTouchPresence` szerint mozdul: a telefon aktív, az állapot `home` vagy `away`, és vagy az engedély `granted`, vagy a jelentés Wi-Fi-otthon (`status === "home"` és `source === "wifi"`). Ezek a típusok nem mozgatják: `monitoring_disabled`, `monitoring_enabled`. A `permission_changed` csak akkor mozgatja, ha az új állapot `granted`.

Az elavulás a `lastPresenceUpdate` órát nézi, nem a `lastSeen` órát. Az ablak a `presence_stale_minutes` beállítás, alapérték 45 perc. Egy figyelt telefon akkor friss, ha az engedély megvan (vagy a Wi-Fi-otthon kivétel él), az állapot `home` vagy `away`, és a jelenléti óra az ablakon belül van.

A `displayState` az admin táblában: `disabled`, `presence_inactive`, `permission_denied`, `stale`, vagy maga az állapot. A még friss Wi-Fi-otthon `home` feliratot kap akkor is, ha az engedély nem `granted`.

## Összesítés

A `someoneHome` igaz, ha legalább egy friss figyelt telefon `home`. Az `allAway` csak akkor igaz, ha minden figyelt telefon friss és `away`. Egy elavult telefon `hasStale` értéket ad, és akkor az `allAway` hamis. A `blocksAutomation` a `hasStale` vagy a `noDevices`.

## Mi parancsolhat a központnak

A `presenceStore.js` `classify` függvénye:

- Minden `presence_transition`-től eltérő eseménytípus `baseline_only` / `decisionEligible: false`.
- A `presence_transition_max_age_sec` értéknél (alapérték 600 másodperc) régebbi váltás `transition_too_old`.
- A telefonnak már figyeltnek kellett lennie. A figyelés bekapcsolása ugyanabban a jelentésben `membership_change` vagy `not_previously_monitored`, és nem élesít.
- Az előző sornak frissnek kell lennie (`baseline_after_stale`). A 45 perce csendes telefon a következő jelentéssel nem élesít.
- Az állapotnak tényleg `home` és `away` között kell váltania.
- Az új sornak frissnek kell lennie.

Az `eventId` kötelező. A `presence_event_dedup` beszúrása ugyanabban a tranzakcióban van, mint az eszközsor. Ismételt `eventId` esetén `duplicate: true`, és a `planPresenceCommand` `duplicate_event` értéket ad. Egy esemény, amelyhez már tartozik `automation.command_sent`, másodszor `duplicate_command`.

A `POST /api/automation/presence` csak bearer. A body `deviceId` mezője egyezzen a JWT `did` claimjével.

## Amit a telefon küldhet

A `source` értéke `geofence`, `wifi` vagy `both`. A `status` értéke `home` vagy `away`. A telefon nem küld `uncertain` értéket. Azt, hogyan választ otthont és távolt, a [Flutter alkalmazás](mobile.md) írja le.
