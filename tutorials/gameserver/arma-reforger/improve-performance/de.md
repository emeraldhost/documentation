---
slug: "performance-verbessern"
language: "de"
title: "So verbesserst Du die Performance auf Deinem Arma Reforger Server"
description: "Performance auf einem Arma Reforger Server verbessern – Server-FPS, Sichtweiten, KI und Navmesh"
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
short_title: "Performance verbessern"
sort: 12
related: ["gameserver/arma-reforger/disable-ai", "gameserver/arma-reforger/configure-server", "gameserver/arma-reforger/read-server-log", "gameserver/arma-reforger/troubleshoot-server"]
---
Die Performance Deines Arma Reforger Servers hängt vor allem von den Server-FPS, den Sichtweiten, der Anzahl der KI-Einheiten und den installierten Mods ab. In dieser Anleitung zeigen wir Dir, welche Einstellungen Du dafür in der Verwaltung und in der `config.json` anpassen kannst.

> [!NOTE]
> Einige Werte der `config.json` werden bei jedem Serverstart aus dem **Config-Editor** der Verwaltung überschrieben. Die hier beschriebenen Einträge unter `gameProperties` und `operating` gehören nicht dazu und bleiben erhalten. Einen Überblick über alle Einträge findest Du unter [Server konfigurieren](/tutorials/gameserver/arma-reforger/configure-server).

## Server-FPS begrenzen

Die Server-FPS legen fest, wie oft Dein Server die Spielwelt pro Sekunde berechnet. Bohemia Interactive empfiehlt dringend, die Server-FPS auf einen Wert zwischen 60 und 120 zu begrenzen – ohne Begrenzung kann der Server versuchen, alle verfügbaren Ressourcen zu nutzen.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Maximale Server-FPS eintragen**\
   Wechsle in den **Expertenmodus** und trage im Bereich **Betrieb und Leistung** im Feld **Maximale Server-FPS** einen Wert zwischen `60` und `120` ein. Standardmäßig ist `120` eingestellt.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!WARNING]
> Lass das Feld **Maximale Server-FPS** nicht leer. Ein leeres Feld bedeutet keine Begrenzung – der Server kann dann versuchen, alle verfügbaren Ressourcen zu nutzen.

## Performance messen

Mit dem Feld **FPS ins Log schreiben alle** schreibt Dein Server in regelmäßigen Abständen eine Zeile mit Leistungswerten in die Konsole und in das Server-Log. So kannst Du prüfen, ob Deine Änderungen etwas bewirken.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Intervall eintragen**\
   Wechsle in den **Expertenmodus** und trage im Bereich **Betrieb und Leistung** im Feld **FPS ins Log schreiben alle** ein, nach wie vielen Sekunden jeweils eine neue Zeile ausgegeben werden soll, z.B. `60` für einmal pro Minute. Mit `0` ist die Ausgabe deaktiviert.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!TIP]
> **Beispiel**
>
> ```text
> FPS: 60.0, frame time (avg: 16.7 ms, min: 9.3 ms, max: 23.7 ms), Mem: 3291106 kB, Player: 2, AI: 104, Veh: 0 (17), Proj (S: 12, M: 0, G: 0 | 12), RplItemsS: 410, RplItemsC0: 17068
> ```

### Werte der Leistungsstatistik

| Wert | Bedeutung |
| ---- | --------- |
| `FPS` | Aktuelle Server-FPS |
| `frame time` | Durchschnittliche (`avg`), minimale (`min`) und maximale (`max`) Zeit, die der Server für ein Frame benötigt |
| `Mem` | Aktuelle Speichernutzung in Kilobyte, wie sie der Server intern meldet |
| `Player` | Anzahl der Spieler auf dem Server |
| `AI` | Anzahl der KI-Einheiten, die aktuell auf dem Server gespawnt sind |
| `Veh` | Die Zahl in Klammern ist die Anzahl der Fahrzeuge, die aktuell auf dem Server gespawnt sind |

> [!NOTE]
> Der Wert bei `Mem` ist nur ein ungefährer Wert des Servers und kann von der tatsächlichen Speichernutzung abweichen.

> [!TIP]
> Wie Du ältere Ausgaben im Server-Log findest, erfährst Du unter [Server-Log auslesen](/tutorials/gameserver/arma-reforger/read-server-log).

## Sichtweiten in der config.json anpassen

Die Sichtweiten Deines Servers stellst Du im **Config-Editor** im Bereich **Gameplay und Sicht** ein. Die Felder schreiben die passenden Einträge unter `gameProperties` in der `config.json`. Niedrigere Werte für **Maximale Sichtweite** und **Netzwerk-Sichtweite** können die Last auf Deinem Server verringern, da weniger Objekte an die Spieler übertragen werden. Beachte dabei, dass Objekte außerhalb der **Netzwerk-Sichtweite** nicht an die Spieler übertragen werden.

| Feld im Config-Editor | Eintrag in der config.json | Bereich | Nach der Installation | Beschreibung |
| --------------------- | -------------------------- | ------- | --------------------- | ------------ |
| **Maximale Sichtweite** | `serverMaxViewDistance` | 500 – 10000 | `500` | Maximale Sichtweite auf dem Server in Metern |
| **Netzwerk-Sichtweite** (Expertenmodus) | `networkViewDistance` | 500 – 5000 | `1000` | Maximale Reichweite in Metern, in der Objekte über das Netzwerk an die Spieler übertragen werden |
| **Minimale Grasdistanz** (Expertenmodus) | `serverMinGrassDistance` | 0 oder 50 – 150 | `50` | Minimale Grasdistanz in Metern, die den Spielern vorgegeben wird. Mit `0` wird keine Distanz vorgegeben. |

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Werte anpassen**\
   Trage im Bereich **Gameplay und Sicht** die gewünschten Werte ein. Die Felder **Netzwerk-Sichtweite** und **Minimale Grasdistanz** siehst Du erst, wenn Du in den **Expertenmodus** wechselst.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

## KI-Anzahl begrenzen

Viele KI-Einheiten erhöhen die Last auf Deinem Server deutlich. Mit dem Feld **KI-Limit** im **Config-Editor** im Bereich **Betrieb und Leistung** legst Du eine Obergrenze fest. Ist sie erreicht, können keine weiteren KI-Einheiten gespawnt werden. Nach der Installation steht das Feld auf `-1`, es ist also kein Limit gesetzt.

> [!TIP]
> Wie Du das **KI-Limit** einträgst oder die KI komplett deaktivierst, erfährst Du unter [KI deaktivieren oder begrenzen](/tutorials/gameserver/arma-reforger/disable-ai).

## Navmesh-Streaming deaktivieren (optional)

Die KI nutzt ein sogenanntes Navmesh, um sich auf der Karte zu bewegen. Ist das Navmesh-Streaming aktiv, lädt der Server dieses Navmesh nach und nach. Ist es deaktiviert, lädt der Server das gesamte Navmesh in den Arbeitsspeicher. Das sorgt für eine etwas bessere Server-Performance und schnellere Reaktionen von sich bewegenden KI-Einheiten, braucht aber mehr Arbeitsspeicher.

Gesteuert wird das über den Eintrag `disableNavmeshStreaming` im Bereich `"operating"` der `config.json`. Dafür gibt es kein Feld im **Config-Editor**. Nach der Installation steht dort `"disableNavmeshStreaming": []`, das Navmesh-Streaming ist auf Deinem Server also bereits für alle Navmeshes deaktiviert.

| Wert | Wirkung |
| ---- | ------- |
| Eintrag nicht vorhanden | Navmesh-Streaming ist aktiv |
| `[]` | Navmesh-Streaming ist für alle Navmeshes deaktiviert (nach der Installation) |
| `["Soldiers", "BTRlike"]` | Navmesh-Streaming ist nur für die angegebenen Navmeshes deaktiviert |

> [!WARNING]
> Je nach Karte benötigt Dein Server ohne Navmesh-Streaming bis zu mehrere hundert MB mehr Arbeitsspeicher. Prüfe, ob der Arbeitsspeicher Deines Servers ausreicht, z.B. über den Wert `Mem` der [Leistungsstatistik](#werte-der-leistungsstatistik).

So änderst Du den Eintrag, z.B. wenn der Arbeitsspeicher knapp wird:

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **config.json öffnen**\
   Öffne die Datei `config.json` im Hauptverzeichnis und suche den Bereich `"operating"`.

4. **Eintrag anpassen**\
   Um das Navmesh-Streaming wieder zu aktivieren, entferne die Zeile `"disableNavmeshStreaming": []`. Steht der Eintrag nicht an letzter Stelle im Bereich `"operating"`, entfernst Du das Komma am Ende der Zeile mit. Ist er der letzte Eintrag, entferne stattdessen das Komma am Ende des Eintrags davor. Um das Streaming nur für bestimmte Navmeshes zu deaktivieren, trägst Du deren Namen in die Klammern ein:

   ```json
   "operating": {
     ...
     "disableNavmeshStreaming": ["Soldiers", "BTRlike"],
     ...
   }
   ```

   `...` steht für die übrigen, unveränderten Einträge im Bereich `"operating"`.

   > [!TIP]
   > Prüfe die Datei nach dem Bearbeiten mit einem JSON-Formatter wie [JSONLint](https://jsonlint.com/) – ein fehlendes oder überzähliges Komma reicht, damit der Server nicht startet.

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

> [!NOTE]
> Fehlt der Eintrag in Deiner `config.json` und möchtest Du das Navmesh-Streaming deaktivieren, füge im Bereich `"operating"` die Zeile `"disableNavmeshStreaming": []` hinzu. Gibt es noch keinen Bereich `"operating"`, lege ihn auf oberster Ebene nach dem Bereich `"game"` an und setze ein Komma hinter die schließende Klammer von `"game"`.

## Mods reduzieren

Jeder Mod erhöht die Last auf Deinem Server. Besonders Mods, die viele Objekte, Fahrzeuge oder KI-Einheiten hinzufügen, wirken sich auf die Performance aus. Nutze daher nur die Mods, die Du wirklich brauchst, und entferne nicht mehr benötigte Einträge aus dem Bereich `"mods"` – stoppe dazu vorher Deinen Server. Wie Du Mods verwaltest, erfährst Du unter [Mods hinzufügen](/tutorials/gameserver/arma-reforger/add-mods).
