# Push and the log

[Magyar](hu/push.md)

`fcm/dispatcher.js` `classifyChange` is the only map from an MQTT change to a phone notification.

| Change | Category | Title | Body | Dedup key |
|---|---|---|---|---|
| Zone field `alarm` becomes `true`, `"True"`, or `1` | `alarm` | `Riasztás` | `{zone} riasztás`, or `Riasztás` if the zone key is empty | `alarm:{zone}` |
| Partition `current_state` starts with `armed`, or is `armed_away`, `armed_home`, `armed_night` | `arm_disarm` | `Élesítve` | `{partition}: {state}` | `arm:{partition}:{state}` |
| Partition `current_state` is `disarmed` | `arm_disarm` | `Hatástalanítva` | `{partition}: disarmed` | `disarm:{partition}` |
| Trouble value becomes true | `trouble` | `Rendszerhiba` | the topic's last segment | `trouble:{key}` |
| Interface offline | `offline` | `Kapcsolat megszakadt` | `PAI/MQTT offline` | `offline` |
| Interface online | `offline` | `Kapcsolat helyreállt` | `PAI/MQTT online` | `online` |

Boolean `arm`, `arm_stay`, and `arm_sleep` fields are ignored because `current_state` already covers them. `current_state=triggered` does not send an alarm push. `audible_alarm`, `silent_alarm`, `strobe_alarm`, and `alarms_in_memory` do not send an alarm push. A zone `alarm` becoming false does not send one.

`shouldDedup` drops a second intent with the same key inside `DEDUP_MS`, 30000 ms. A deduped intent returns before `dispatchPush`, so it does not insert `fcm_dispatch`.

`dispatchPush` loads devices that have a token. User notification prefs win over the device `notify_*` columns. Category keys in prefs are `alarm`, `arm_disarm`, `trouble`, and `offline`. A token Google marks `UNREGISTERED` or `NOT_FOUND` is cleared. `INVALID_ARGUMENT` does not clear every token.

One `fcm_dispatch` row is inserted for the whole send, not one row per phone. The description is `{event} sent={sent} skipped={skipped} failed={failed}`. `result` is `ok` when `sent > 0`, `skipped` when everyone was skipped and nobody failed, otherwise `error`. Metadata stores `category`, `dedupKey`, `title`, `body`, `recipients`, `sent`, `skipped`, `failed`, `results`, and the FCM mode. Older rows may lack `body`. The alarm list rebuilds it from `dedupKey` `alarm:{zone}` as `{zone} riasztás`.

`fcm/client.js` mode resolution is in [Install](install.md). The Android channel id sent to FCM must match `pairemote_alarm_v` plus digits. Anything else is replaced by the safe default. DNS failures retry 3 times.

## Phone log categories

`GET /api/alarm/events` accepts `limit` (1 to 100, default 50), `offset`, `type`, and `category`. Categories are `alarm`, `control`, `zones`, and `system`.

`category=alarm` does not read `partition_change` or `zone_change`. `listAlarmNotices` returns `event_type = fcm_dispatch` rows whose metadata `category` is `alarm` and whose metadata `sent` is greater than 0. One sent alarm push is one row. The description returned to the phone is `alarmNoticeText`: the stored title and body joined as `{title} — {body}` when they differ. A push that did not reach a phone (`sent` 0) is absent. An arm push is absent from this category.

The other categories still use the mobile type whitelist, which does not include `fcm_dispatch`. `control` matches arm, disarm, éles, hatástalan, stay, sleep, and control words, and excludes descriptions that contain `.alarm=` or the secondary alarm flags. `zones` matches zone words and the built-in zone keys, after control and the legacy active-alarm SQL are excluded. `system` is what remains. The legacy `activeAlarmSql` (triggered, or `.alarm=true`) is used only to keep those MQTT rows out of control and zones. It is not the alarm tab.

The installed app shows an `fcm_dispatch` description as stored. `EventFormatter.humanize` returns that description unchanged so the notification sentence is not shortened to the zone name.
