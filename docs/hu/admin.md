# Webes admin

[English](../admin.md)

A felület FlowFuse Dashboard 2.0, a `scripts/gen-dashboard-flows.js` generálja a `node-red/flows.json` fájlba. A felcsatolás `/admin`. A be nem lépett `GET /` a `/admin-login` útra megy. A belépett admin a `/admin` útra.

Minden oldal Vue-sablon, közös fejléccel, kijelentkezés gombbal és lábléccel. A lábléc a szerzői jogot, a `/api/health` verzióját (`PAIREMOTE_VERSION`, `v` előtaggal, ha a szöveg számjeggyel kezdődik), egy GitHub-ikont a `https://github.com/aicon/PaiRemote_Server` címre, és egy könyvikont a `https://aicon.github.io/pairemote-docs/hu/` címre mutat.

Oldalak, oldalsáv-sorrendben:

| Sorrend | Oldalsáv neve | Útvonal | Mit hív |
|---|---|---|---|
| 1 | Áttekintés | `/admin/overview` | `GET /api/admin/overview` |
| 2 | Felhasználók | `/admin/users` | `GET/POST/PUT/DELETE /api/admin/users` |
| 3 | Eszközök | `/admin/devices` | `GET/DELETE /api/admin/devices` |
| 4 | Automatizálás · Jelenlét | `/admin/automation-presence` | `GET /api/automation/presence`, `PATCH` és `DELETE /api/automation/devices/:deviceId` |
| 5 | Automatizálás · Időzítő | `/admin/automation-schedules` | `/api/automation/schedules` |
| 6 | Automatizálás · Napló | `/admin/automation-log` | `GET /api/automation/events` |
| 7 | Eseménynapló | `/admin/events` | `GET /api/admin/events` |
| 8 | Rendszer | `/admin/system` | `GET /api/admin/system`, `POST /api/admin/backup` |

Az áttekintés a PAI-t, az MQTT-t, a tápot, a partíciókat és a zónákat mutatja. Az órák a szerver riasztózónáját használják, nem a böngésző találgatását. A naplósorok második formázója ugyanennek a zónának a `formatInTimeZone` függvénye.

Felhasználót `user` vagy `admin` szereppel lehet létrehozni, átnevezni, kikapcsolni, törölni, új jelszót adni neki, vagy a munkameneteit visszavonni. Az utolsó admin őrei a [Hitelesítés](auth.md) fejezetben vannak.

Az eszközök a szerver eszközsorait listázzák (azonosító, felhasználó, név, platform, van-e tárolt FCM-token, last seen). A telefon jelenléti jelzőit nem szerkesztik.

## Jelenlét oldal

Az összesítő kártyák megmondják, van-e valaki otthon, és mindenki távol van-e. Az eszközoszlop csak a nevet mutatja. A név gomb. A párbeszéd a teljes `deviceId` értéket és egy másolás gombot mutat. Nincs külön információ-jel.

A széles elrendezés tömör tábla. `max-width: 900px` alatt ugyanaz az adat kártya: név és jelvény, forrás, `lastSeen` és `lastPresenceUpdate`, a csak olvasható telefonmezők, az admin `enabled` jelölőnégyzet, valamint Átnevezés / Törlés. A `presenceActive`, az `autoArmEnabled`, az `autoDisarmEnabled` és a `permissionState` nem `v-model` bevitel. Ezek a telefoné. Az admin `enabled` jelölőnégyzet a patch végpontot hívja.

Az időzítők és az automatizálási napló ugyanazt a széles tábla / keskeny kártya váltást használja. Az időzítő mezői: név, `night` vagy `yard` mód (felirat: Éjszaka és Udvar), kezdet, vég, hét napjai, engedélyezés. Az automatizálási napló a `source` szerint szűr: `presence`, `timer`, `manual`, vagy mind.

Az oldal kérdezget. A jelenlét oldalon nincs külön Frissítés gomb. A telefonmezők a kérdezés alatt is csak olvashatók.

## Rendszer oldal

A rendszer az API elérhetőségét és verzióját, az MQTT-t, az SQLite journal módot, a WAL méretét, ha a fájl létezik, az FCM-módot, a vezérlési módot és a mentésmegtartást mutatja. Az „Azonnali mentés” a `POST /api/admin/backup` útvonalat hívja, amely ugyanazt a mentősegédet futtatja, mint a belépőpont hurka.
