---
slug: "map-aendern"
language: "de"
title: "So änderst Du die Map auf Deinem BeamMP Server"
description: "Map auf einem BeamMP Server ändern"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["beammp"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Map ändern"
sort: 5
related: ["gameserver/beammp/add-mods", "gameserver/beammp/add-savegame", "gameserver/beammp/change-max-cars", "gameserver/beammp/change-max-players"]
---

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Map auswählen**\
   Trage im Bereich **Karte und Fahrzeuge** im Feld **Karte** den gewünschten Wert ein. Standard ist `/levels/gridmap_v2/info.json`.

   | Wert | Map |
   |------|-----|
   | `/levels/gridmap_v2/info.json` | Grid Map V2 |
   | `/levels/automation_test_track/info.json` | Automation Test Track |
   | `/levels/east_coast_usa/info.json` | East Coast USA |
   | `/levels/hirochi_raceway/info.json` | Hirochi Raceway |
   | `/levels/italy/info.json` | Italy |
   | `/levels/jungle_rock_island/info.json` | Jungle Rock Island |
   | `/levels/industrial/info.json` | Industrial |
   | `/levels/small_island/info.json` | Small Island |
   | `/levels/smallgrid/info.json` | Small Grid |
   | `/levels/utah/info.json` | Utah |
   | `/levels/west_coast_usa/info.json` | West Coast USA |
   | `/levels/driver_training/info.json` | Driver Training |
   | `/levels/derby/info.json` | Derby |

   Der Wert muss immer die Form `/levels/<Name>/info.json` haben, sonst lässt er sich nicht speichern.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.
