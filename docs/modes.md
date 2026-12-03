# Partitions and modes

[Magyar](hu/modes.md)

`node-red/lib/alarm/modeEngine.js` watches two partitions. The house and the yard come from `alarmConfig.js`. With no `ALARM_PARTITIONS` the house key is `Simi_haz` (display name Ház) and the yard key is `Simi_udvar` (display name Udvar). The night barrier is the zone with `night_bypass`, default key `Udvar_sorompo` (display name Udvar sorompó). Night is not `arm_sleep`. Night is house disarmed, yard away, and that barrier bypassed.

## Observed modes

`observeMode` reads MQTT and returns one of these. `canonicalizePartition` maps the raw `current_state` plus the alarm flags.

| Mode | House | Yard | Barrier |
|---|---|---|---|
| `off` | `DISARMED` | `DISARMED` | not part of the match |
| `house_only` | away family | `DISARMED` | |
| `yard_only` | `DISARMED` | away family | not bypassed |
| `full` | away family | away family | not bypassed |
| `home` | stay family | `DISARMED` | |
| `night` | `DISARMED` | away family | bypassed |
| `legacy_sleep` | sleep family | `DISARMED` | |
| `alarm` | either side is `ALARM` | | |
| `unknown` | either side is `UNKNOWN` and nothing above matched | | |
| `mixed` | any other combination | | |

Away family is `ARMING_AWAY` or `ARMED_AWAY`. A yard with a 0 second exit delay can jump from disarmed to `ARMED_AWAY` with no `ARMING_AWAY`. Stay family is `ARMING_STAY` or `ARMED_STAY`. Sleep family is `ARMING_SLEEP` or `ARMED_SLEEP`.

`ALARM` is set when `alarm`, `audible_alarm`, `silent_alarm`, or `strobe_alarm` is truthy, or when `current_state` contains `alarm` or equals `in_alarm`.

Labels in `MODE_LABELS`: Kikapcsolva, Csak ház, Csak udvar, Teljes védelem, Otthon, Éjszaka, Vegyes, Ismeretlen, RIASZTÁS, and Sleep (nem Éjszaka).

## Commands

`setOperatingMode` accepts `off`, `house_only`, `yard_only`, `full`, `home`, and `night`. It rejects `invalid_mode`, `pai_or_mqtt_offline` (in `live` control mode, when availability or `pai_status` is not online), and `partition_busy` when the house or the yard lock is held.

The commands are sequential. There is no extra pause between house and yard. Per-command start windows in `modeEngine.js`:

| Window | Milliseconds |
|---|---|
| Arm start (`ARM_START_TIMEOUT_MS`) | 25000 |
| Disarm (`DISARM_TIMEOUT_MS`) | 20000 |
| Bypass wait inside the runtime | 5000 unless `bypassTimeoutMs` is set |

Finish window from `alarmConfig.js` `FINISH_TIMEOUT_MS`, used by `_finishTimeoutForMode`:

| Mode | Milliseconds |
|---|---|
| `yard_only` and `night` | 15000 |
| `off`, `house_only`, `full`, `home`, and the default | 40000 |

The finish wait treats away family as success for an away command, so a 0 second yard counts as away before `ARMED_AWAY` if the panel publishes `ARMING_AWAY`. The separate presence settle wait does not. That wait is described in [Priority](priority.md).

`partitionSatisfiesCommand` skips a publish when the partition already matches the command. Disarming an already disarmed partition would otherwise time out.

## What each mode sends

`off` disarms the house, disarms the yard, then clears the barrier bypass. `observeMode("off")` ignores bypass, so a sticky night bypass would otherwise keep the "barrier bypassed" flag after a full disarm.

`house_only` disarms the yard, clears the bypass, arms the house.

`yard_only` disarms the house, clears the bypass, and arms the yard only when the clear forced a re-arm or the yard is not already in the away family.

`home` disarms the yard, clears the bypass, and sends `arm_stay` to the house.

`night` disarms the house, sets the barrier bypass, waits until `bypassed` is true, then arms the yard.

`full` does not disarm both partitions first. `planFullTransition` and the `full` branch in `runtime.js`:

- From `yard_only`: clear bypass if needed, arm the house, arm the yard only if it is not already away.
- From `night`: clear the bypass. If the panel refuses that while the yard is armed, the runtime disarms the yard, clears the bypass, arms the house, and arms the yard again (`neededRearmYard`).
- From `home` or `legacy_sleep`: the house is stay or sleep. The SP6000 will not take that partition straight to away, so the house is disarmed first, then armed away, then the yard is armed.
- From `house_only`: clear bypass if needed, arm the yard. The house is already away.
- From `off`: clear bypass if needed, arm the house, arm the yard.

In the running `full` branch the bypass is cleared first, then a stay or sleep house is disarmed, then the house is armed, then the yard is armed unless it is already away or must be re-armed.

While idle, and not in night or alarm, `_maybeHealStickyBarrier` clears a bypass that a keypad left behind.

## The partition clock

`last_toggled_at` moves only when `shouldStampTransition` is true. Both the previous mark and the next mark must be real, and they must differ. Watched fields are `current_state`, `alarm`, `audible_alarm`, `silent_alarm`, and `strobe_alarm`. `ready_status` and a zone open or close do not stamp the clock.

`currentStateMark` maps `triggered` and any state containing `trigger` or `alarm` to `alarm`. PAI publishes `current_state=triggered` while a partition is in alarm. Without that mapping a later `disarmed` was dropped and the clock stayed on the previous arm time. `ready`, empty, `unknown`, and `not_ready` return null and do not move the time.

## Low-level arm route

`POST /api/alarm/arm` accepts `arm`, `arm_stay`, `arm_sleep`, and `arm_force` on partition `all`, `Simi_haz`, or `Simi_udvar`. `POST /api/alarm/disarm` sends `disarm`. The public route always calls `submitCommand` with `simulate: true`. In `mock` control mode that confirms inside the runtime. The admin-only `POST /api/alarm/mock-timeout` is the hook that passes `simulate: false`, and only while `PAIREMOTE_CONTROL_MODE` is `mock`.
