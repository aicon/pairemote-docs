# Presence

[Magyar](hu/presence.md)

Presence is a table of phones, not a panel mode. `presenceAggregate.js` answers four questions: is anyone home, is everyone away, is a monitored phone stale, and is there no monitored phone. Those booleans are what the timer and the presence engine read. The phone does not arm by itself.

## Three flags

| Field | Meaning |
|---|---|
| `enabled` | Admin switch. The phone cannot set it. A body field named `enabled` is ignored |
| `presenceActive` | The phone's own monitoring switch. `monitoring_enabled` sets it true. `monitoring_disabled` sets it false. A later heartbeat that still says `presenceActive: true` does not turn it back on |
| `permissionState` | `granted`, `denied`, or `unknown` |

`isMonitored` is `enabled === true` and `presenceActive === true`. A denied permission does not remove the phone from the monitored set.

## Two clocks

`lastSeen` moves on every accepted report. `lastPresenceUpdate` moves only in `shouldTouchPresence`: the phone is active, status is `home` or `away`, and either permission is `granted` or the report is Wi-Fi home (`status === "home"` and `source === "wifi"`). These event types do not move it: `monitoring_disabled`, `monitoring_enabled`. `permission_changed` moves it only when the new state is `granted`.

Stale looks at `lastPresenceUpdate`, not `lastSeen`. The window is the setting `presence_stale_minutes`, default 45 minutes. A monitored phone is fresh when permission is granted (or the Wi-Fi-home exception applies), status is `home` or `away`, and the presence clock is inside the window.

`displayState` for the admin table: `disabled`, `presence_inactive`, `permission_denied`, `stale`, or the status itself. Wi-Fi home that is still fresh displays as `home` even when permission is not `granted`.

## Aggregate

`someoneHome` is true when at least one fresh monitored phone is `home`. `allAway` is true only when every monitored phone is fresh and `away`. One stale phone makes `hasStale` true, and then `allAway` is false. `blocksAutomation` is `hasStale` or `noDevices`.

## What may command the panel

`classify` in `presenceStore.js`:

- Any event type other than `presence_transition` is `baseline_only` / `decisionEligible: false`.
- A transition older than `presence_transition_max_age_sec` (default 600 seconds) is `transition_too_old`.
- The phone must already have been monitored. Turning monitoring on in the same report is `membership_change` or `not_previously_monitored` and does not arm.
- The previous row must be fresh (`baseline_after_stale`). A phone that has been quiet for 45 minutes does not arm on the next report.
- Status must actually change between `home` and `away`.
- The new row must be fresh.

`eventId` is required. The insert into `presence_event_dedup` is in the same transaction as the device row. A repeated `eventId` comes back `duplicate: true` and `planPresenceCommand` returns `duplicate_event`. A second command for an event that already has `automation.command_sent` is `duplicate_command`.

`POST /api/automation/presence` is bearer-only. The body's `deviceId` must equal the JWT `did`.

## Sources the phone may send

`source` must be `geofence`, `wifi`, or `both`. `status` must be `home` or `away`. The phone does not send `uncertain`. How the phone chooses home and away is in [Flutter app](mobile.md).
