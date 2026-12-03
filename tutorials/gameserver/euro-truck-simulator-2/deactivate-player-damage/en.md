---
slug: "deactivate-player-damage"
language: "en"
title: "How to Disable Player Damage on Your Euro Truck Simulator 2 Server"
description: "Step-by-step guide on how to disable player damage on your Euro Truck Simulator 2 server."
tags: []
date: "2025-09-09"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["euro-truck-simulator-2"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Deactivate Player Damage"
sort: 4
related: ["gameserver/euro-truck-simulator-2/add-mods", "gameserver/euro-truck-simulator-2/create-backup", "gameserver/euro-truck-simulator-2/join-server", "gameserver/euro-truck-simulator-2/kick-ban-players"]
---

1. **Open the dashboard**\
   Open the dashboard of your Euro Truck Simulator 2 server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Turn off damage**\
   In the **Traffic and gameplay** group, turn off the **Collision damage** switch. Crashes between players then have no effect.

4. **Save and restart**\
   Click **Review and save** and choose **Restart**.

The Config Editor writes the value as `player_damage: false` to the `server_config.sii` file. Since the server rewrites this file when it stops, the Config Editor always stops it first before saving.
