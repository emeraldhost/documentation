---
slug: "change-map"
language: "en"
title: "How to Change the Map on Your DayZ Server"
description: "Change the map on a DayZ server, e.g. to Sakhal or the new Nasdara map"
tags: []
date: "2026-04-08"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["dayz"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Map"
sort: 5
related: ["gameserver/dayz/add-savegame", "gameserver/dayz/adjust-loot", "gameserver/dayz/change-time", "gameserver/dayz/configure-pvp"]
---

You can switch between the four official maps:

| Map | DLC |
|-----|-----|
| **Chernarus** | – (base game) |
| **Livonia** | Livonia |
| **Sakhal** | DayZ Frostline |
| **Nasdara** | DayZ Badlands |

**Nasdara** is the newest map. It was released on October 15, 2026 together with the **DayZ Badlands** DLC and Update 1.30 and, at 267 km², it is the largest official DayZ map.

> [!WARNING]
> You don't need to buy a DLC for your server. Your players, however, need the matching DLC: for servers running Sakhal, Bohemia Interactive requires DayZ Frostline, and for Livonia the Livonia DLC. For Nasdara, players will most likely need DayZ Badlands as well – Bohemia has not officially confirmed this yet.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Set the map**\
   Choose the desired map in the **Map** field in the **World and time** section. The **Config Editor** writes your choice as `template` into the `class Missions` section of the `serverDZ.cfg` file:

   | Choice in the Map field | Value in the serverDZ.cfg |
   |-------|-----|
   | **Chernarus** (default) | `dayzOffline.chernarusplus` |
   | **Livonia (DLC)** | `dayzOffline.enoch` |
   | **Sakhal (DLC Frostline)** | `dayzOffline.sakhal` |
   | **Nasdara (DLC Badlands)** | `dayzOffline.nasdara` |

4. **Restart the server**\
   Save the setting and restart your server.

> [!IMPORTANT]
> Nasdara is only available from version 1.30. If the **Automatic updates** switch in the **Server and logs** section of the **Config Editor** in the dashboard is on, your server updates automatically on start. Check whether the `dayzOffline.nasdara` folder exists in the `/mpmissions/` folder. If it is missing, your server is not up to date yet.

> [!NOTE]
> On first startup with a new map, a new world is automatically generated. Your previous progress on the old map is preserved.
