# Flutter app

[Magyar](hu/mobile.md)

The app is Android, package `com.aicon.pairemote`, `minSdk` at least 23, ABI `arm64-v8a` only. `lib/navigation/app_shell.dart` shows four pages after login: `ControlScreen` (Kezelő), `ZonesScreen` (Zónák), `EventsScreen` (Napló), `SettingsScreen` (Beállítások). A user who must change their password sees only `ChangePasswordScreen`.

The API base is the compile-time default in `lib/config/app_config.dart`: `https://pairemote.776515.xyz`. `AlarmWebSocketService` connects to `/ws/alarm` with the bearer header and reconnects with exponential backoff from 1 second, doubling, capped at 60 seconds.

`LocaleProvider` stores `app_language` as `system`, `hu`, `en`, or `de`. `system` passes a null locale and Flutter follows the device. Speech does not follow that automatic path. `ttsLanguageTag` maps `en` to `en-US`, `de` to `de-DE`, and every other code, including `system`, to `hu-HU`.

## Home screen, zones, log, settings

The control screen shows the mode snapshot from `/api/alarm/mode` and the live socket, and sends `POST /api/alarm/mode`. The HTTP control timeout in `AlarmService` is 75 seconds, which covers the server finish window of 40 seconds plus settle.

Zones come from `GET /api/alarm/zones`. Display names are the map in `lib/ui/display_names.dart` (Ház, Udvar, Udvar sorompó, and the other built-in labels).

The log calls `GET /api/alarm/events` with `category` set by the chip: all (no category), `alarm`, `control`, `zones`. The system category exists on the server. The chip row on the log screen is Mind, Riasztás, Vezérlés, Zónák. An empty page shows the empty-state string. Load-more uses `eventsTotal` of that filtered query. `fcm_dispatch` text is shown as returned. See [Push and the log](push.md).

Settings holds account, theme, language, notification toggles (`PUT /api/devices/notification-prefs`), the presence choices, the home circle, the Wi-Fi list, schedules, and the speech switch. Notification channels are created in `MainActivity`. The base id is `pairemote_alarm`.

## Maps key

`android/app/build.gradle.kts` `readMapsApiKey` reads `GOOGLE_MAPS_API_KEY` from the environment. If that is empty it reads `misc/google_api_key.txt` two directories above the Android project (`rootProject.file("../../misc/google_api_key.txt")`). The string is injected as the manifest placeholder `MAPS_API_KEY` on `com.google.android.geo.API_KEY`. An empty key logs `Google Maps API key missing` and the map stays blank.

GitHub Actions (`.github/workflows/build-android-apk.yml`) passes `secrets.GOOGLE_MAPS_API_KEY` into that environment variable. The same workflow checks the upload keystore's SHA-256 against `secrets.ANDROID_UPLOAD_CERT_SHA256`. The repository does not store a SHA-1 fingerprint and does not contain a Google Cloud billing account. Restricting the key to package `com.aicon.pairemote` plus the upload certificate, and enabling billing for the Maps SDK, is done in Google Cloud, outside this source tree. Local release builds use `android/key.properties` when it is present, so the sideload signature matches the Play upload key.

The circle editor is `location_arming_screen.dart` with `google_maps_flutter`. `HomeGeofence.minRadius` is 500. `HomeGeofence.clampRadius` and `GeofenceRegistrar` both clamp to 500–2000 metres. A stored radius below 500 is raised to 500.

## Geofence without a continuous GPS stream

`GeofenceRegistrar` registers one geofence, request id `home`, through `LocationServices.getGeofencingClient`. Transitions arrive at `GeofenceBroadcastReceiver` (`com.aicon.pairemote.action.GEOFENCE_TRANSITION`). `ExitCheckBootReceiver` handles `BOOT_COMPLETED` and re-registers from `GeofenceStore`. The store keeps the circle in `pairemote_geofence` preferences. This is the hardware geofence. It is not a fused-location callback every few seconds.

`ForegroundCircleWatch` is separate. It samples only while the circle editor is open, every `INTERVAL_MS` 5000 ms, at high accuracy, and holds a mock fix for `MOCK_HOLD_MS` 30000 ms. It does not run as the background detector.

## Exit check

An exit transition does not immediately mean away. `ExitCheck.kt`:

| Constant | Value |
|---|---|
| `EARLIEST_DELAY_MS` | 75000 |
| `CHECKING_WINDOW_MS` | 30000 |
| `RETRY_AFTER_DEADLINE_MS` | 60000 |
| `COOLDOWN_MS` | 180000 |
| `MAX_ACCURACY_METERS` | 100 |

`ExitAlarmScheduler` fires `com.aicon.pairemote.action.EXIT_CHECK` when the earliest delay has passed. `ExitCheckCoordinator` then takes high-accuracy samples for up to `SAMPLE_BUDGET_MS` 8000 ms. `CircleReading` returns unclear when accuracy is above 100 metres or not positive. A confirmed exit records the next cooldown. A failed or unclear sample can retry after the deadline. The phone does not send away for an exit that is still pending. `CombinedPresence` treats `exitPending` as not home.

## Wi-Fi

`WifiPresence` keeps the SSID list on the device. The manifest does not declare `ACCESS_WIFI_STATE` or `NEARBY_WIFI_DEVICES`. From Android 10 the connected SSID is redacted unless location is allowed and location services are on. A hidden name because location is missing keeps the previous home. Wi-Fi off, an unknown network, or an empty name is uncertain, never away. A readable saved network is home even without location permission.

`ROAM_HOLD_MS` is 25000. Losing the association starts a hold. During the hold the track stays home so an access-point roam is not an away. `WifiHomeList` stores several names, separated by `U+001E`, in `pairemote_wifi`.

`CombinedPresence.combine` sends nothing by itself. Home if the geofence is home or Wi-Fi is home. Both home uses source `BOTH`. Away only when the geofence is away, location is readable, no exit is pending, and Wi-Fi is not home. Unknown plus unknown is unknown. Every other mix is uncertain. Uncertain is not posted.

## Heartbeat and retries

While the process is alive, `PresencePublisher` runs a Dart timer every 15 minutes. `PresenceHeartbeatScheduler` also enqueues a WorkManager unique periodic work `pairemote-presence-heartbeat` every 15 minutes. WorkManager may defer a 15 minute request toward 15–20 minutes under Doze. The worker posts a heartbeat, not a departure. The native base URL in `PresenceHeartbeat.kt` is `https://pairemote.776515.xyz`.

A real home/away change is `presence_transition`. The first report and a repeated place are heartbeat or `initial_sync`. `PresenceSendCursor.retryDelays` after a failed send are 5 seconds, 15 seconds, 45 seconds, 120 seconds, then 300 seconds. A separate unique work `pairemote-presence-retry` drains the queue. The publisher refuses a response that says `decisionEligible: true` when the posted type was not `presence_transition`.

`lastSeen` on the server moves on those posts. `lastPresenceUpdate` moves only for a fresh home/away touch. The stale window the publisher comments as 45 minutes is the server setting, not a timer inside the phone.

## Background checklist

`BackgroundReadiness` reads whether the app is ignoring battery optimizations and can open the system screens for that, for notifications, and for the vendor pages declared in the manifest queries: `com.miui.securitycenter`, `com.samsung.android.lool`, `com.samsung.android.sm`. The readiness list in the app is the checklist: notifications, location including background, battery unrestricted, and the vendor autostart page when the package exists. Xiaomi can still stop the process. A missed Wi-Fi callback is unreadable, not away.

## Schedules on the phone

`SchedulesScreen` and `ScheduleEditScreen` edit the server list. Modes in the form are the public modes `night` and `yard`. Overnight is `end` minutes less than or equal to `start` minutes, matching the server. The displayed zone is the server `alarmTimeZone`. The editor does not invent a second zone from the handset.

## Speech

The switch is under notification settings and is stored by `TokenStorage`, default off. `PanelAnnouncer.announce` speaks only when `shouldSpeakPanelEvent` is true:

- the switch is on
- the socket baseline is ready
- `source` is `presence`
- `deviceId` on the event equals this phone's client device id
- `action` is `arm` or `disarm`

Timer confirms and another phone's presence confirm are silent. The Hungarian arm line is "A riasztórendszer sikeresen élesítve lett, a teljes védelem aktív." The disarm line is "A riasztórendszer sikeresen ki lett kapcsolva, a védelem hatástalanítva." English and German lines are in `tts_phrases.dart`. The event must already be `automation.panel_confirmed`, which the server writes only after the 120 second settle wait for presence.
