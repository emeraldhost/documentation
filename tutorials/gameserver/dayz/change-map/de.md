---
slug: "map-aendern"
language: "de"
title: "So änderst Du die Map auf Deinem DayZ Server"
description: "Map auf einem DayZ Server ändern, z.B. auf Sakhal oder die neue Map Nasdara"
tags: []
date: "2026-04-08"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["dayz"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Map ändern"
sort: 5
related: ["gameserver/dayz/add-savegame", "gameserver/dayz/adjust-loot", "gameserver/dayz/change-time", "gameserver/dayz/configure-pvp"]
---

Du kannst zwischen den vier offiziellen Maps wechseln:

| Map | DLC |
|-----|-----|
| **Chernarus** | – (Hauptspiel) |
| **Livonia** | Livonia |
| **Sakhal** | DayZ Frostline |
| **Nasdara** | DayZ Badlands |

**Nasdara** ist die neueste Map. Sie ist am 15. Oktober 2026 mit dem DLC **DayZ Badlands** und dem Update 1.30 erschienen und mit 267 km² die größte offizielle Map von DayZ.

> [!WARNING]
> Für Deinen Server musst Du kein DLC kaufen. Die Spieler benötigen aber das passende DLC: Für Server mit Sakhal setzt Bohemia Interactive DayZ Frostline voraus, für Livonia das Livonia DLC. Für Nasdara ist davon auszugehen, dass Spieler ebenfalls DayZ Badlands benötigen – offiziell bestätigt hat Bohemia das bisher nicht.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Map festlegen**\
   Wähle im Bereich **Welt und Zeit** im Feld **Karte** die gewünschte Map. Der **Config-Editor** schreibt Deine Auswahl als `template` in den Abschnitt `class Missions` der Datei `serverDZ.cfg`:

   | Auswahl im Feld Karte | Wert in der serverDZ.cfg |
   |------|-----|
   | **Chernarus** (Standard) | `dayzOffline.chernarusplus` |
   | **Livonia (DLC)** | `dayzOffline.enoch` |
   | **Sakhal (DLC Frostline)** | `dayzOffline.sakhal` |
   | **Nasdara (DLC Badlands)** | `dayzOffline.nasdara` |

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!IMPORTANT]
> Nasdara gibt es erst ab Version 1.30. Ist in der Verwaltung im **Config-Editor** im Bereich **Server und Logs** der Schalter **Automatische Updates** eingeschaltet, aktualisiert sich Dein Server beim Start automatisch. Prüfe, ob im Ordner `/mpmissions/` der Ordner `dayzOffline.nasdara` vorhanden ist. Fehlt er, ist Dein Server noch nicht auf dem aktuellen Stand.

> [!NOTE]
> Beim ersten Start mit einer neuen Map wird automatisch eine neue Welt generiert. Dein bisheriger Spielfortschritt der alten Map bleibt erhalten.
