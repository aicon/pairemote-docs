# Operations

[Magyar](hu/operations.md)

## Grey map

`readMapsApiKey` found an empty string. A local build looks at `GOOGLE_MAPS_API_KEY` and then `misc/google_api_key.txt`. A GitHub build looks at the `GOOGLE_MAPS_API_KEY` secret. The manifest placeholder is still applied when the string is empty, and Maps draws a grey surface. The key also has to be allowed, in Google Cloud, for package `com.aicon.pairemote` and the certificate that signed the APK. The workflow checks that certificate's SHA-256 against `ANDROID_UPLOAD_CERT_SHA256`. Billing for the Maps SDK is a Google Cloud setting. It is not a file in the repository.

## `EAI_AGAIN`

FCM calls `oauth2.googleapis.com` and the FCM HTTP endpoint. `retryTransient` tries three times, waiting 500 ms and then 1500 ms, for `EAI_AGAIN` and the other codes listed in [Install](install.md). The `pairemote` service does not set `NODE_OPTIONS` and does not set a `dns:` list. If the retries still fail, the dispatch row's `result` is `error` and `sent` is 0. That row does not appear on the alarm tab.

## Xiaomi and Samsung killing the process

The manifest queries the vendor security packages so the readiness screen can open them. `BOOT_COMPLETED` re-registers the geofence from the stored circle. WorkManager keeps the 15 minute heartbeat. None of that is a guarantee. If the process is gone, a Wi-Fi transition that never fires stays unreadable. `WifiPresence` treats unreadable as uncertain, not away, so a killed process does not by itself arm the panel. The server then goes stale 45 minutes after the last `lastPresenceUpdate`, and both the timer and presence stop commanding until a fresh home or away arrives.

## A guest or a caretaker left at home

`someoneHome` is true when any fresh monitored phone is home. `allAway` requires every monitored phone to be fresh and away. One phone still home blocks presence arm and keeps the timer's "someone home" condition true, so a night or yard rule can still start at its minute if the panel is `off`. Turning that phone's monitoring off (`presenceActive` false) removes it from the monitored set. An admin `enabled` false does the same. A phone with monitoring on and a denied location permission stays monitored, is not fresh, sets `hasStale`, and blocks automation with `permission_denied` when that is why the aggregate is stale. Wi-Fi home with a hidden SSID caused by missing location is the exception: it can stay fresh and home.

## A stale phone

Stale is 45 minutes without `lastPresenceUpdate`, or a monitored phone that is not a fresh home/away. `lastSeen` can be new because of a heartbeat that did not qualify as a presence touch. Heartbeats do not clear a stale block unless they also update `lastPresenceUpdate`. A real `presence_transition` after the phone was stale is `baseline_after_stale` and does not arm. The next transition, once the baseline is fresh, can.

## The alarm tab shows one line

That line is one sent alarm push. Several zones in alarm are several pushes and several lines, four seconds apart or otherwise. Clearing flags (`alarm=false`, strobe, silent, audible, memory) are not lines. If a line is missing, `fcm_dispatch` for that zone has `sent` 0 or was deduped inside 30 seconds and never inserted.

## Healthcheck failing at start

The start period is 180 seconds. The check wants HTTP 200 or 503 from `/api/health`, a database that can be written, and `mqtt-status.json` with `connected: true`. MQTT down fails the check even when HTTP returns 503. `database is locked` at migration is why every sqlite invocation sets `.timeout 5000` and `busy_timeout` 5000. A second writer during boot still waits those 5 seconds, then fails if the lock remains.

## Control mode

`PAIREMOTE_CONTROL_MODE=mock` confirms inside the runtime and does not require PAI online. `live` rejects `setOperatingMode` with `pai_or_mqtt_offline` unless both availability and `pai_status` are online. Leave `mock` until that is intentional.

## Where logs are

Container stdout is Node-RED. Automation decisions are rows from `GET /api/automation/events` (`automation.skipped` carries `skipReason`). Panel changes are `GET /api/admin/events` and, for the phone, `GET /api/alarm/events`. FCM outcome is the `fcm_dispatch` description `sent=` `skipped=` `failed=`.
