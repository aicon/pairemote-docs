# Timer

[Magyar](hu/schedules.md)

Rules live in SQLite and run inside `scheduleEngine.js`. The phone edits the same list through `/api/automation/schedules`. A rule has a name, `enabled`, mode `night` or `yard`, `startTime` and `endTime` as `HH:MM`, and `days` as weekday numbers `0` (Sunday) through `6` (Saturday). Stored mode `yard` becomes engine mode `yard_only`. Stored mode `night` becomes engine mode `night`.

Every rule uses one zone from `scheduleStore.alarmZone`: the `alarm_timezone` setting, else the container `TZ` if it is a valid IANA name, else `Europe/Bucharest`. The phone must not send `DateTime.timeZoneName`. The server ignores a per-rule zone that disagrees with this clock. `mapRule` overwrites `timezone` with `alarmZone()`.

## The window belongs to the start day

`days` selects the civil date of the start. If `endTime` is less than or equal to `startTime` in minutes, the end is the next civil day (`isOvernight` / `windowForStartDate`). A Monday 22:30–06:00 rule starts on Monday and ends on Tuesday. It does not also start because Tuesday is in `days`, unless Tuesday itself is selected.

`classifyInstant` calls a minute `due` when `now` is inside `[utc, utc+60000)`. After that minute it is `past`. Before it, `future`.

## DST

`resolveLocal` looks up the real UTC instant of a civil minute.

- A missing spring minute does not exist. The function walks forward, at most 180 minutes, to the next minute that does exist (`shifted: true`).
- A repeated autumn minute exists twice. `matchingInstants` sorts the hits and `resolveLocal` keeps the earlier UTC instant (`folded: true` when there are two).

The probe uses `Intl.DateTimeFormat` with the IANA zone. It does not use a fixed offset and it does not hard-code `Europe/Budapest`.

## Start

On each tick, due starts are ordered by `rank` (night is 0, yard is 1), then `createdAt`, then id. `startDecision` allows the command only when all of these hold:

- there is at least one monitored phone (`no_devices` otherwise)
- no monitored phone is stale (`stale_presence`)
- `someoneHome` is true (`nobody_home` otherwise)
- the observed mode is exactly `off` (`panel_not_disarmed` otherwise)

A timer never replaces a manual mode, a presence full arm, or another partial mode. The first failed attempt for that window is stored in `lastStartKey` with the skip reason, so the same window is not retried on the next tick.

A confirmed start writes the binding: `ruleId`, `engineMode`, `publicMode`, `windowKey` (the start date `YYYY-MM-DD`), and `activatedAt`.

## End

At the due end minute, the engine disarms to `off` only when the binding is still the active one and the observed mode is still `binding.engineMode`. If the observed mode is something else and it is not `unknown` or `mixed`, the skip reason is `panel_mode_changed` and the binding is left for `reconcileBinding` to drop when the panel no longer matches. `unknown` and `mixed` do not disarm and do not drop the binding on that tick.

## Power cut

`boot` calls `recover` before `tick`. If `lastTickAt` is empty, recovery only stores the current time and returns `bootstrapped: true`. It does not look backward. That is the first start of an empty state, not a missed window.

If `lastTickAt` exists, every enabled rule's start that fell strictly after the last tick and is now `past`, and whose `lastStartKey` is not that window, is logged as `automation.skipped` with `missed_start`. `markStart` records `missed_start`. The engine does not arm.

A bound window whose end is now `past` is a missed end. If the observed mode is `unknown` or `mixed`, recovery returns `deferred: true` and does not tick yet. If the observed mode is still the bound engine mode, recovery sends disarm with `recovery: true`. On confirm it marks the end `disarmed` and clears the binding. If the panel was changed by hand, the missed end does not disarm.

The presence engine can release the binding with reason `presence_upgrade` when a real departure raises a partial mode to full. After that release, the morning `endTime` does not turn the full arm off.
