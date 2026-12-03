---
slug: "change-map"
language: "en"
title: "How to Change the Map on Your Soulmask Server"
description: "Change the map on a Soulmask server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["soulmask"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Map"
sort: 4
related: ["gameserver/soulmask/add-mods", "gameserver/soulmask/add-savegame", "gameserver/soulmask/change-max-players", "gameserver/soulmask/change-server-name"]
---

You can switch between the available maps.

> [!WARNING]
> For the Shifting Sands map you need the **Shifting Sands DLC**. All players must also own the DLC. When switching maps, players will be prompted to create a new character.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Select map**\
   In the **World and saving** section, select the desired map in the **Map** field:

   | Selection | World folder on the server |
   |-----------|----------------------------|
   | **Cloud Mist Forest** (default) | `Level01_Main` |
   | **Shifting Sands** (DLC) | `DLC_Level01_Main` |

4. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> Every map has its own world. When you switch to a map for the first time, the server starts a new world there. The world of the other map stays in its folder and is loaded again as soon as you switch back.

> [!TIP]
> You currently cannot set up a cross-map cluster of two servers, in which players travel between both maps, yourself in the dashboard. More on this in [Setup Shifting Sands](/tutorials/gameserver/soulmask/setup-shifting-sands).
