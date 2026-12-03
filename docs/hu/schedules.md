# Időzítő

[English](../schedules.md)

A szabályok SQLite-ban élnek, és az `scheduleEngine.js` futtatja őket. A telefon ugyanazt a listát szerkeszti a `/api/automation/schedules` úton. Egy szabálynak van neve, `enabled` jelzője, `night` vagy `yard` módja, `HH:MM` formájú `startTime` és `endTime` ideje, és `days` napjai: `0` vasárnap, `6` szombat. A tárolt `yard` mód motormódja `yard_only`. A tárolt `night` mód motormódja `night`.

Minden szabály egy zónát használ, a `scheduleStore.alarmZone` értékét: az `alarm_timezone` beállítás, különben a konténer `TZ` értéke, ha érvényes IANA-név, különben `Europe/Bucharest`. A telefon nem küldhet `DateTime.timeZoneName` értéket. A szerver felülírja az ettől eltérő szabályzónát. A `mapRule` a `timezone` mezőt az `alarmZone()` értékére cseréli.

## Az ablak az indulás napjáé

A `days` az indulás polgári dátumát választja. Ha az `endTime` percben kisebb vagy egyenlő a `startTime` értékével, a vég a következő polgári nap (`isOvernight` / `windowForStartDate`). Egy hétfő 22:30–06:00 szabály hétfőn indul és kedden ér véget. Nem indul attól is, hogy a kedd benne van a `days` listában, hacsak a kedd maga nincs kiválasztva.

A `classifyInstant` egy percet `due` állapotúnak mond, ha a `now` a `[utc, utc+60000)` intervallumban van. Azután `past`. Előtte `future`.

## Téli és nyári idő

A `resolveLocal` egy polgári perc valódi UTC-pillanatát keresi.

- A tavaszi hiányzó perc nem létezik. A függvény előre lép, legfeljebb 180 percet, a következő létező percig (`shifted: true`).
- Az őszi ismétlődő perc kétszer létezik. A `matchingInstants` sorba rendezi a találatokat, és a `resolveLocal` a korábbi UTC-pillanatot tartja meg (`folded: true`, ha kettő van).

A próba az `Intl.DateTimeFormat` függvényt használja az IANA-zónával. Nem használ rögzített eltolást, és nem égeti bele a `Europe/Budapest` nevet.

## Indulás

Minden tickben a esedékes indulások sorrendje: `rank` (az éjszaka 0, az udvar 1), aztán `createdAt`, aztán az azonosító. A `startDecision` csak akkor engedi a parancsot, ha mindez igaz:

- van legalább egy figyelt telefon (különben `no_devices`)
- egy figyelt telefon sem elavult (különben `stale_presence`)
- a `someoneHome` igaz (különben `nobody_home`)
- a megfigyelt mód pontosan `off` (különben `panel_not_disarmed`)

Az időzítő nem cserél le kézi módot, jelenléti teljes élesítést vagy más részleges módot. Az ablak első sikertelen próbája a `lastStartKey` mezőbe kerül a kihagyás okával, ezért ugyanaz az ablak a következő tickben nem próbálkozik újra.

A megerősített indulás kötést ír: `ruleId`, `engineMode`, `publicMode`, `windowKey` (az indulás dátuma `YYYY-MM-DD`), `activatedAt`.

## Vég

Az esedékes végpercben a motor csak akkor kapcsol `off` módra, ha a kötés még az aktív, és a megfigyelt mód még a `binding.engineMode`. Ha a megfigyelt mód más, és nem `unknown` vagy `mixed`, a kihagyás oka `panel_mode_changed`, és a kötést a `reconcileBinding` ejti el, amikor a központ már nem egyezik. Az `unknown` és a `mixed` azon a tick-en nem kapcsol ki, és nem ejti el a kötést.

## Áramszünet

A `boot` a `tick` előtt hívja a `recover` függvényt. Ha a `lastTickAt` üres, a helyreállítás csak az aktuális időt menti, és `bootstrapped: true` értéket ad. Nem néz visszafelé. Ez egy üres állapot első indulása, nem egy kimaradt ablak.

Ha a `lastTickAt` létezik, minden engedélyezett szabály olyan indulása, amely szigorúan az utolsó tick után esett, most `past`, és a `lastStartKey` nem az az ablak, `automation.skipped` eseményként naplózódik `missed_start` okkal. A `markStart` feljegyzi a `missed_start` értéket. A motor nem élesít.

Egy kötött ablak, amelynek a vége már `past`, kimaradt vég. Ha a megfigyelt mód `unknown` vagy `mixed`, a helyreállítás `deferred: true` értéket ad, és még nem tickel. Ha a megfigyelt mód még a kötött motormód, a helyreállítás hatástalanítást küld `recovery: true` jelzéssel. Megerősítéskor a véget `disarmed` értékkel jelöli, és törli a kötést. Ha a központot kézzel átállították, a kimaradt vég nem kapcsol ki.

A jelenléti motor `presence_upgrade` okkal elengedheti a kötést, amikor egy valódi távozás részleges módot teljesre emel. Ezután a reggeli `endTime` nem kapcsolja ki azt a teljes élesítést.
