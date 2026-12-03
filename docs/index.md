# PaiRemote

[Magyar változat](hu/index.md)

PaiRemote is a self-hosted path from a Paradox SP6000 panel to a phone. Paradox Alarm Interface (PAI) talks to the panel through the IP150 and publishes MQTT. PaiRemote Server, a Node-RED 4.0.9 image with a Node.js runtime and a SQLite database in WAL mode, reads that MQTT, exposes a REST API and the WebSocket `/ws/alarm`, and can send Firebase Cloud Messaging. The Flutter app is the phone client.

This book describes the server source in [aicon/PaiRemote_Server](https://github.com/aicon/PaiRemote_Server) and the app source in [aicon/PaiRemote_Mobile](https://github.com/aicon/PaiRemote_Mobile). It does not replace those repositories.

## Chapters

- [Architecture](architecture.md) is the data path and who owns each decision.
- [Install](install.md) is Docker, every environment variable the server reads, and a compose example.
- [Partitions and modes](modes.md) is the SP6000 dual-partition engine.
- [Authentication](auth.md) is JWT, the `did` claim, refresh, the admin cookie, and CSRF.
- [Presence](presence.md) is multi-phone home and away.
- [Timer](schedules.md) is the central schedule engine, including DST.
- [Priority](priority.md) is manual, then presence, then timer.
- [Push and the log](push.md) is `fcm_dispatch` and the phone log categories.
- [Web admin](admin.md) is the Dashboard 2.0 screens.
- [HTTP and WebSocket](api.md) is the route contract.
- [Flutter app](mobile.md) is the phone.
- [Operations](operations.md) is the failures that show up in real use.

## Where the code lives

| Piece | Repository |
|---|---|
| Server, admin GUI, image | [aicon/PaiRemote_Server](https://github.com/aicon/PaiRemote_Server) |
| Android app | [aicon/PaiRemote_Mobile](https://github.com/aicon/PaiRemote_Mobile) |
| This handbook | [aicon/pairemote-docs](https://github.com/aicon/pairemote-docs) |

The stable server image is `ghcr.io/aicon/pairemote_server:1.0.6` (also `:latest`), from the `main` branch. The moving image is `ghcr.io/aicon/pairemote_server:dev`. The app package name is `com.aicon.pairemote`. The stable phone release is 1.0.10 (10019). The default API base compiled into `lib/config/app_config.dart` is `https://pairemote.776515.xyz`.
