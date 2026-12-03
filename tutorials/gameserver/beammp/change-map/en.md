---
slug: "change-map"
language: "en"
title: "How to Change the Map on Your BeamMP Server"
description: "Change map on a BeamMP server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["beammp"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Map"
sort: 4
related: ["gameserver/beammp/add-mods", "gameserver/beammp/add-savegame", "gameserver/beammp/change-max-cars", "gameserver/beammp/change-max-players"]
---

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Select map**\
   In the **Map and vehicles** section, enter the desired value in the **Map** field. The default is `/levels/gridmap_v2/info.json`.

   | Value | Map |
   |-------|-----|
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

   The value must always have the form `/levels/<name>/info.json`, otherwise it cannot be saved.

4. **Restart the server**\
   Save the setting and restart your server.
