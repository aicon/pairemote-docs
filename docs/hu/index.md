# PaiRemote

[English](../index.md)

A PaiRemote saját gépen futó út egy Paradox SP6000 központtól a telefonig. A Paradox Alarm Interface (PAI) az IP150-en át beszél a központtal, és MQTT-t publikál. A PaiRemote Server egy Node-RED 4.0.9 kép, Node.js futással és WAL módban lévő SQLite adatbázissal. Ez olvassa az MQTT-t, REST API-t és `/ws/alarm` WebSocketet ad, és Firebase Cloud Messaging értesítést küldhet. A Flutter alkalmazás a telefonos kliens.

Ez a könyv az [aicon/PaiRemote_Server](https://github.com/aicon/PaiRemote_Server) és az [aicon/PaiRemote_Mobile](https://github.com/aicon/PaiRemote_Mobile) forrását írja le. Nem helyettesíti azokat a tárolókat.

## Fejezetek

- Az [Architektúra](architecture.md) az adat útja, és hogy melyik döntés kié.
- A [Telepítés](install.md) a Docker, a szerver által olvasott összes környezeti változó, és egy compose-példa.
- A [Partíciók és módok](modes.md) az SP6000 kétpartíciós motor.
- A [Hitelesítés](auth.md) a JWT, a `did` claim, a refresh, az admin süti és a CSRF.
- A [Jelenlét](presence.md) a többtelefonos otthon és távol.
- Az [Időzítő](schedules.md) a központi szabálymotor, a téli és nyári átállással együtt.
- A [Prioritás](priority.md) a kézi, aztán a helyalapú, aztán az időalapú lánc.
- A [Push és napló](push.md) az `fcm_dispatch` és a telefon naplókategóriái.
- A [Webes admin](admin.md) a Dashboard 2.0 képernyők.
- A [HTTP és WebSocket](api.md) az útvonalszerződés.
- A [Flutter alkalmazás](mobile.md) a telefon.
- Az [Üzemeltetés](operations.md) a valós használatban előjövő hibák.

## Hol van a kód

| Darab | Tároló |
|---|---|
| Szerver, admin felület, kép | [aicon/PaiRemote_Server](https://github.com/aicon/PaiRemote_Server) |
| Android-alkalmazás | [aicon/PaiRemote_Mobile](https://github.com/aicon/PaiRemote_Mobile) |
| Ez a kézikönyv | [aicon/pairemote-docs](https://github.com/aicon/pairemote-docs) |

A stabil szerverkép a `ghcr.io/aicon/pairemote_server:1.0.6` (és a `:latest`), a `main` ágról. A mozgó kép a `ghcr.io/aicon/pairemote_server:dev`. Az alkalmazás csomagneve `com.aicon.pairemote`. A stabil telefonkiadás az 1.0.10 (10019). A `lib/config/app_config.dart` alapértelmezett API-címe `https://pairemote.776515.xyz`.
