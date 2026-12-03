---
slug: "server-konfigurieren"
language: "de"
title: "So konfigurierst Du Deinen Arma Reforger Server"
description: "Arma Reforger Server über den Config-Editor und die config.json konfigurieren"
tags: []
date: "2026-10-02"
visibility: "public"
cta: "gameserver"
product_keys: ["arma-reforger"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server konfigurieren"
sort: 10
related: ["gameserver/arma-reforger/use-rcon", "gameserver/arma-reforger/improve-performance", "gameserver/arma-reforger/change-scenario-settings", "gameserver/arma-reforger/enable-crossplay"]
---
Die Einstellungen Deines Arma Reforger Servers findest Du an zwei Stellen:

- in der Verwaltung Deines Servers im **Config-Editor** – hier legst Du fast alles fest, z.B. Servername, Passwörter, Szenario, Sichtweiten, Voice-Chat, KI, RCON und die Admin-Liste
- in der Datei `config.json` im Hauptverzeichnis Deines Servers – hier stellst Du die wenigen Einträge ein, für die es kein Feld im **Config-Editor** gibt, z.B. Mods oder die Szenario-Einstellungen im `missionHeader`

## Einstellungen im Config-Editor

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Werte anpassen**\
   Passe die gewünschten Felder an (siehe Tabelle unten).

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

### Verfügbare Felder

| Feld | Bereich | Beschreibung |
|------|---------|-------------|
| **Servername** | Allgemein | Name Deines Servers im Server-Browser (höchstens 100 Zeichen) |
| **Server-Passwort** | Allgemein | Passwort, das Spieler zum Beitreten eingeben müssen. Leer lassen für einen öffentlichen Server. Höchstens 64 Zeichen, darf nicht nur aus Zahlen, + und - bestehen. |
| **Admin-Passwort** | Allgemein | Passwort, mit dem Du Dich im Spiel als Admin anmeldest – siehe [Admin werden](/tutorials/gameserver/arma-reforger/become-admin). Das Passwort muss mindestens 3 und höchstens 64 Zeichen lang sein, darf keine Leerzeichen enthalten und nicht nur aus Zahlen, + und - bestehen. |
| **Maximale Spieler** | Allgemein | Maximale Anzahl an Spielern auf Deinem Server (`1` bis `128`) |
| **Szenario** | Allgemein | Das Szenario, das Dein Server lädt – siehe [Szenario ändern](/tutorials/gameserver/arma-reforger/change-scenario). Alle IDs der im Spiel enthaltenen Szenarien stehen nach dem Start in der Konsole. |
| **In der Serverliste** | Allgemein | Schalter: eingeschaltet wird Dein Server im Server-Browser angezeigt, ausgeschaltet ist er dort ausgeblendet und nur per Direktverbindung erreichbar |
| **Crossplay** | Allgemein | Schalter: eingeschaltet können auch Spieler auf Xbox und PlayStation 5 beitreten, ausgeschaltet nur PC-Spieler – siehe [Crossplay nutzen](/tutorials/gameserver/arma-reforger/enable-crossplay) |
| **Mods sind Pflicht** (Expertenmodus) | Allgemein | Schalter: eingeschaltet müssen Spieler alle Mods des Servers laden, um beizutreten. Einzelne Mods können das in der Modliste anders festlegen – siehe [Mods hinzufügen](/tutorials/gameserver/arma-reforger/add-mods). |
| **Nur Ego-Perspektive** | Gameplay und Sicht | Schalter: eingeschaltet sind alle Spieler auf die Ego-Perspektive (First Person) beschränkt, ausgeschaltet ist die Third-Person-Ansicht erlaubt |
| **Maximale Sichtweite** | Gameplay und Sicht | Maximale Sichtweite auf dem Server in Metern (`500` bis `10000`) – siehe [Performance verbessern](/tutorials/gameserver/arma-reforger/improve-performance) |
| **Automatisch speichern alle** | Gameplay und Sicht | Abstand der automatischen Speicherungen in Minuten (`0` bis `60`, `0` schaltet sie ab). Gilt nur, wenn das Szenario Spielstände unterstützt. |
| **Netzwerk-Sichtweite** (Expertenmodus) | Gameplay und Sicht | Reichweite in Metern, in der der Server Daten über Fahrzeuge und Figuren an die Spieler überträgt (`500` bis `5000`) |
| **Minimale Grasdistanz** (Expertenmodus) | Gameplay und Sicht | Minimale Grasdistanz in Metern, die den Spielern vorgegeben wird (`0` oder `50` bis `150`). Mit `0` wird keine Distanz vorgegeben. |
| **Funk zwischen Fraktionen** (Expertenmodus) | Gameplay und Sicht | Voice-Chat – siehe [Voice-Chat einstellen](#voice-chat-einstellen) |
| **Funkanzeige aus** (Expertenmodus) | Gameplay und Sicht | Voice-Chat – siehe [Voice-Chat einstellen](#voice-chat-einstellen) |
| **Anzeige für Direktsprache aus** (Expertenmodus) | Gameplay und Sicht | Voice-Chat – siehe [Voice-Chat einstellen](#voice-chat-einstellen) |
| **BattlEye** | Sicherheit und RCON | Schalter: eingeschaltet ist der BattlEye-Anti-Cheat aktiv, ausgeschaltet ist BattlEye deaktiviert. Ohne BattlEye wird Dein Server PlayStation-5-Spielern im Server-Browser nicht angezeigt – siehe [Crossplay nutzen](/tutorials/gameserver/arma-reforger/enable-crossplay). |
| **Schnelle Validierung** (Expertenmodus) | Sicherheit und RCON | Schalter: prüft beim Beitreten schnell, ob die Spieldaten der Spieler zum Server passen |
| **RCON-Passwort** (Expertenmodus) | Sicherheit und RCON | Passwort für den Fernzugriff per RCON. Das Passwort muss mindestens 3 und höchstens 64 Zeichen lang sein, darf keine Leerzeichen enthalten und nicht nur aus Zahlen, + und - bestehen – siehe [RCON verwenden](/tutorials/gameserver/arma-reforger/use-rcon). |
| **RCON-Rechte** (Expertenmodus) | Sicherheit und RCON | **Nur lesen** oder **Volle Rechte** für RCON-Tools – siehe [RCON verwenden](/tutorials/gameserver/arma-reforger/use-rcon#rcon-berechtigungen-festlegen) |
| **RCON-Verbindungen** (Expertenmodus) | Sicherheit und RCON | Wie viele RCON-Tools gleichzeitig verbunden sein dürfen (`1` bis `16`) |
| **KI aus** | Betrieb und Leistung | Schalter: eingeschaltet ist die KI komplett abgeschaltet – siehe [KI deaktivieren oder begrenzen](/tutorials/gameserver/arma-reforger/disable-ai) |
| **KI-Limit** | Betrieb und Leistung | Maximale Anzahl gleichzeitiger KI-Figuren (`-1` bis `10000`, `-1` = unbegrenzt) |
| **Warteschlange** (Expertenmodus) | Betrieb und Leistung | Wie viele Spieler warten dürfen, wenn der Server voll ist (`0` bis `50`, `0` schaltet die Warteschlange ab) |
| **Platz frei halten** (Expertenmodus) | Betrieb und Leistung | Wie viele Sekunden der Platz eines gekickten Spielers reserviert bleibt (`5` bis `300`) |
| **Spielerdaten speichern alle** (Expertenmodus) | Betrieb und Leistung | Abstand in Sekunden, in dem der Server die Daten der Spieler speichert (`1` bis `3600`) |
| **Spielerzahl in der Lobby abgleichen** (Expertenmodus) | Betrieb und Leistung | Schalter: gleicht die Spielerliste der Lobby mit dem Server-Browser ab, damit dort die richtige Spielerzahl steht |
| **Maximale Server-FPS** (Expertenmodus) | Betrieb und Leistung | Obergrenze für die Server-FPS (Standard: `120`). Erlaubt sind `1` bis `1000`. |
| **FPS ins Log schreiben alle** (Expertenmodus) | Betrieb und Leistung | Abstand in Sekunden, in dem der Server Leistungswerte wie FPS, Speicherverbrauch, Spieler- und KI-Anzahl ins Log schreibt. `0` schaltet die Ausgabe ab. Siehe [Performance verbessern](/tutorials/gameserver/arma-reforger/improve-performance#performance-messen) und [Server-Log auslesen](/tutorials/gameserver/arma-reforger/read-server-log). |
| **Automatische Updates** | Server | Schalter: eingeschaltet sind automatische Server-Updates aktiv, ausgeschaltet nicht – siehe [Automatische Updates steuern](/tutorials/gameserver/arma-reforger/control-automatic-updates) |
| **Zusätzliche Startparameter** (Expertenmodus) | Server | Weitere Startparameter für den Server. Nach der Installation steht hier `-loadSessionSave`, damit der Server beim Start den letzten Spielstand lädt. |
| **RCON-Port** (Expertenmodus) | Server | Port, über den RCON-Tools den Server erreichen. Nur zur Anzeige. |
| **Query-Port** (Expertenmodus) | Server | Port, über den Server-Browser und Tools Infos wie die Spielerzahl abfragen. Nur zur Anzeige. |
| **Admins ohne Passwort** | Spieler und Rechte | Spieler, die ohne Admin-Passwort Admin sind. Eingetragen wird die IdentityId oder die SteamID64, höchstens 20 Einträge – siehe [Admin hinzufügen](/tutorials/gameserver/arma-reforger/add-admin). |

Felder mit dem Zusatz (Expertenmodus) siehst Du erst, wenn Du im **Config-Editor** in den **Expertenmodus** wechselst. Die Liste **Admins ohne Passwort** findest Du links im Eintrag **Spieler und Rechte**.

> [!NOTE]
> Den RCON-Port und den Query-Port legt EmeraldHost für Deinen Server fest. Im **Expertenmodus** siehst Du sie in den Feldern **RCON-Port** und **Query-Port**, ändern kannst Du sie nicht.

> [!TIP]
> Wenn Du bei **Maximale Server-FPS** einen niedrigeren Wert einträgst, sparst Du Leistung. Mehr dazu findest Du unter [Performance verbessern](/tutorials/gameserver/arma-reforger/improve-performance).

## Was die Verwaltung in der config.json überschreibt

Bei **jedem** Serverstart schreibt die Verwaltung Adressen, Ports und einige Werte aus dem **Config-Editor** in die `config.json`.

> [!WARNING]
> Folgende Einträge der `config.json` werden bei jedem Start überschrieben. Änderst Du sie direkt in der Datei, hat das keine Wirkung:
>
> - `bindAddress`, `bindPort`, `publicAddress`, `publicPort`
> - `a2s` (`address` und `port`)
> - `rcon` → `address`, `port`, `password`
> - `game` → `name`, `password`, `passwordAdmin`, `scenarioId`, `maxPlayers`
>
> Servername, Server-Passwort, Admin-Passwort, Szenario, maximale Spieleranzahl und RCON-Passwort änderst Du deshalb in der Verwaltung im **Config-Editor**. Adressen und Ports legt EmeraldHost fest, sie lassen sich nicht ändern.

Alle anderen Einträge überschreibt die Verwaltung beim Start nicht. Dazu gehören auch die Einträge, die diese Felder im **Config-Editor** schreiben: Sie schreiben ihren Wert beim Speichern direkt in die `config.json`, und dieser Wert bleibt bei jedem Start erhalten.

| Feld im Config-Editor | Eintrag in der config.json |
|-----------------------|----------------------------|
| **In der Serverliste** | `game` → `visible` |
| **Crossplay** | `game` → `crossPlatform` |
| **Mods sind Pflicht** (Expertenmodus) | `game` → `modsRequiredByDefault` |
| **Admins ohne Passwort** | `game` → `admins` |
| **Nur Ego-Perspektive** | `game` → `gameProperties` → `disableThirdPerson` |
| **Maximale Sichtweite** | `game` → `gameProperties` → `serverMaxViewDistance` |
| **Automatisch speichern alle** | `game` → `gameProperties` → `persistence` → `autoSaveInterval` |
| **Netzwerk-Sichtweite** (Expertenmodus) | `game` → `gameProperties` → `networkViewDistance` |
| **Minimale Grasdistanz** (Expertenmodus) | `game` → `gameProperties` → `serverMinGrassDistance` |
| **Funk zwischen Fraktionen** (Expertenmodus) | `game` → `gameProperties` → `VONCanTransmitCrossFaction` |
| **Funkanzeige aus** (Expertenmodus) | `game` → `gameProperties` → `VONDisableUI` |
| **Anzeige für Direktsprache aus** (Expertenmodus) | `game` → `gameProperties` → `VONDisableDirectSpeechUI` |
| **BattlEye** | `game` → `gameProperties` → `battlEye` |
| **Schnelle Validierung** (Expertenmodus) | `game` → `gameProperties` → `fastValidation` |
| **RCON-Rechte** (Expertenmodus) | `rcon` → `permission` |
| **RCON-Verbindungen** (Expertenmodus) | `rcon` → `maxClients` |
| **KI aus** | `operating` → `disableAI` |
| **KI-Limit** | `operating` → `aiLimit` |
| **Warteschlange** (Expertenmodus) | `operating` → `joinQueue` → `maxSize` |
| **Platz frei halten** (Expertenmodus) | `operating` → `slotReservationTimeout` |
| **Spielerdaten speichern alle** (Expertenmodus) | `operating` → `playerSaveTime` |
| **Spielerzahl in der Lobby abgleichen** (Expertenmodus) | `operating` → `lobbyPlayerSynchronise` |

> [!NOTE]
> Bohemia Interactive empfiehlt für öffentliche Server, `fastValidation` immer auf `true` zu lassen und die Server-FPS zu begrenzen. Nach der Installation ist der Schalter **Schnelle Validierung** eingeschaltet, lass ihn für öffentliche Server so. Über **Maximale Server-FPS** ist standardmäßig eine Begrenzung von 120 FPS gesetzt, lass das Feld deshalb nicht leer.

## Aufbau der config.json

Nach der Installation sieht die `config.json` gekürzt so aus. Die Werte in den Bereichen, die die Verwaltung überschreibt, hängen von Deinen Einträgen im **Config-Editor** ab:

```json
{
  "bindAddress": "...",
  "bindPort": 2001,
  "publicAddress": "...",
  "publicPort": 2001,
  "a2s": { "address": "...", "port": 17777 },
  "rcon": {
    "address": "...",
    "port": 19999,
    "password": "...",
    "permission": "monitor",
    "blacklist": [],
    "whitelist": []
  },
  "game": {
    "name": "...",
    "password": "",
    "passwordAdmin": "...",
    "scenarioId": "...",
    "maxPlayers": 32,
    "visible": true,
    "crossPlatform": true,
    "gameProperties": {
      "serverMaxViewDistance": 500,
      "serverMinGrassDistance": 50,
      "networkViewDistance": 1000,
      "disableThirdPerson": false,
      "fastValidation": true,
      "battlEye": true,
      "VONDisableUI": false,
      "VONDisableDirectSpeechUI": false,
      "VONCanTransmitCrossFaction": false
    },
    "mods": []
  },
  "operating": {
    "disableAI": false,
    "aiLimit": -1,
    "lobbyPlayerSynchronise": true,
    "joinQueue": { "maxSize": 12 },
    "disableNavmeshStreaming": [],
    "playerSaveTime": 120,
    "disableServerShutdown": true
  }
}
```

> [!NOTE]
> Ports, Adressen und die übrigen mit `...` gekürzten Werte setzt die Verwaltung automatisch. Die Zahlen bei Ports und Spielern sind hier nur Beispielwerte.

### Einträge, die Du per SFTP ändern kannst

Alle Einträge, die nicht in der Warnung im Abschnitt [Was die Verwaltung in der config.json überschreibt](#was-die-verwaltung-in-der-configjson-uberschreibt) aufgeführt sind, bleiben beim Serverstart erhalten. Hat ein Eintrag ein Feld im **Config-Editor** (siehe die Tabelle dort), stellst Du ihn am besten dort ein. Für diese Einträge gibt es kein Feld, Du passt sie selbst in der `config.json` an:

| Eintrag | Beschreibung |
|---------|-------------|
| `game` → `mods` | Mods, die Spieler beim Beitreten automatisch herunterladen – siehe [Mods hinzufügen](/tutorials/gameserver/arma-reforger/add-mods) |
| `game` → `gameProperties` → `missionHeader` | Überschreibt Einstellungen des Szenarios – siehe [Szenario-Einstellungen ändern](/tutorials/gameserver/arma-reforger/change-scenario-settings) |
| `game` → `gameProperties` → `persistence` → `saveRetention` | Wie viele Speicherstände der Server behält – siehe [Szenario-Einstellungen ändern](/tutorials/gameserver/arma-reforger/change-scenario-settings) |
| `rcon` → `blacklist`, `whitelist` | Erlaubte bzw. gesperrte Befehle für RCON – siehe [RCON verwenden](/tutorials/gameserver/arma-reforger/use-rcon#rcon-berechtigungen-festlegen) |
| `operating` → `disableNavmeshStreaming` | Steuert, ob die KI-Navmeshes nach und nach oder komplett geladen werden – siehe [Performance verbessern](/tutorials/gameserver/arma-reforger/improve-performance#navmesh-streaming-deaktivieren-optional) |
| `operating` → `disableServerShutdown` | Verhindert, dass der Server bei Verbindungsabbrüchen zum Backend herunterfährt – siehe [Häufige Probleme beheben](/tutorials/gameserver/arma-reforger/troubleshoot-server) |

### Einträge im Bereich operating

Der Bereich `operating` steht nach der Installation als eigener Bereich auf oberster Ebene in der `config.json`, also neben `game` und nicht innerhalb davon. Fehlt er in Deiner Datei, kannst Du ihn genau dort selbst hinzufügen.

| Eintrag | Feld im Config-Editor | Beschreibung |
|---------|-----------------------|-------------|
| `joinQueue` → `maxSize` | **Warteschlange** (Expertenmodus) | Größe der Warteschlange beim Beitreten, wenn der Server voll ist (`0` bis `50`, `0` = deaktiviert). Nach der Installation steht hier `12`. |
| `playerSaveTime` | **Spielerdaten speichern alle** (Expertenmodus) | Abstand in Sekunden, in dem der Server die Daten der Spieler speichert. Nach der Installation steht hier `120`. |
| `slotReservationTimeout` | **Platz frei halten** (Expertenmodus) | Wie lange in Sekunden ein Platz für einen gekickten Spieler reserviert bleibt (`5` bis `300`, Standard `60`). Die Reservierung gilt nur für sogenannte Replication Kicks. |
| `disableAI`, `aiLimit` | **KI aus**, **KI-Limit** | KI komplett deaktivieren oder begrenzen – siehe [KI deaktivieren oder begrenzen](/tutorials/gameserver/arma-reforger/disable-ai) |
| `lobbyPlayerSynchronise` | **Spielerzahl in der Lobby abgleichen** (Expertenmodus) | Abgleich der Spieleranzahl mit dem Server-Browser. Nach der Installation eingeschaltet. |
| `disableNavmeshStreaming` | kein Feld | Nach der Installation steht hier `[]`, damit lädt der Server das gesamte Navmesh in den Arbeitsspeicher – siehe [Performance verbessern](/tutorials/gameserver/arma-reforger/improve-performance#navmesh-streaming-deaktivieren-optional) |
| `disableServerShutdown` | kein Feld | Verhalten bei Verbindungsabbrüchen zum Backend. Nach der Installation steht hier `true` – siehe [Häufige Probleme beheben](/tutorials/gameserver/arma-reforger/troubleshoot-server) |

> [!TIP]
> **Beispiel**\
> So sieht ein `operating`-Bereich aus, den Du selbst anlegst, weil er in Deiner Datei fehlt:
>
> ```json
> "operating": {
>   "disableServerShutdown": true
> }
> ```
>
> Achte auf das Komma nach der schließenden Klammer `}` von `game`, damit beide Bereiche korrekt getrennt sind.

## So bearbeitest Du die config.json

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **config.json öffnen**\
   Öffne die Datei `config.json` im Hauptverzeichnis Deines Servers.

4. **Einträge anpassen**\
   Ändere die gewünschten Werte. Achte darauf, dass Du nur Einträge änderst, die nicht von der Verwaltung überschrieben werden.

   > [!WARNING]
   > Die Namen der Einträge unterscheiden Groß- und Kleinschreibung. `VONDisableUI` funktioniert, `vonDisableUI` nicht. Zahlen und `true`/`false` schreibst Du ohne Anführungszeichen.

5. **Datei prüfen**\
   Prüfe den Inhalt der Datei auf Fehler, bevor Du sie speicherst.

   > [!TIP]
   > Kopiere den Inhalt dafür in einen JSON-Formatter wie [JSONLint](https://jsonlint.com/) – ein fehlendes oder überzähliges Komma reicht, damit der Server nicht startet.

6. **Server starten**\
   Speichere die Datei und starte Deinen Server.

> [!IMPORTANT]
> Ist die `config.json` fehlerhaft, startet Dein Server nicht. Erstelle vor größeren Änderungen am besten ein [Backup](/tutorials/gameserver/create-backup), damit Du jederzeit zum vorherigen Stand zurückkehren kannst.

## Voice-Chat einstellen

Den Voice-Chat (VON) stellst Du im **Config-Editor** im **Expertenmodus** im Bereich **Gameplay und Sicht** ein. Die Felder schreiben die passenden Einträge im Bereich `gameProperties` innerhalb von `game` in der `config.json`:

| Feld im Config-Editor | Eintrag in der config.json | Nach der Installation | Beschreibung |
|-----------------------|----------------------------|-----------------------|-------------|
| **Funkanzeige aus** | `VONDisableUI` | ausgeschaltet (`false`) | Eingeschaltet wird die Anzeige für Funk und Sprachchat bei allen Spielern ausgeblendet. Der Sprachchat selbst funktioniert weiter. |
| **Anzeige für Direktsprache aus** | `VONDisableDirectSpeechUI` | ausgeschaltet (`false`) | Eingeschaltet wird nur die Anzeige für Direktsprache bei allen Spielern ausgeblendet |
| **Funk zwischen Fraktionen** | `VONCanTransmitCrossFaction` | ausgeschaltet (`false`) | Eingeschaltet können Spieler auf Funkgeräten anderer Fraktionen senden, ausgeschaltet können sie dort nur mithören |

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor** und wechsle in den **Expertenmodus**.

3. **Schalter setzen**\
   Schalte im Bereich **Gameplay und Sicht** die gewünschten Schalter ein oder aus.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.
