---
slug: "deactivate-player-damage"
language: "en"
title: "How to Disable Player Damage on Your American Truck Simulator Server"
description: "Step-by-step guide on how to disable player damage on your American Truck Simulator server."
tags: []
date: "2025-09-09"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["american-truck-simulator"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Deactivate Player Damage"
sort: 4
related: ["gameserver/american-truck-simulator/add-mods", "gameserver/american-truck-simulator/create-backup", "gameserver/american-truck-simulator/join-server", "gameserver/american-truck-simulator/kick-ban-players"]
---

Whether vehicles take damage in collisions between players is set in the dashboard of your server in the **Config Editor**.

1. **Stop the server**\
   Open the dashboard of your American Truck Simulator server and stop the server. The server settings can only be saved while the server is stopped.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Turn off the switch**\
   In the **Traffic and gameplay** section, turn off the **Collision damage** switch.

4. **Save and start**\
   Save the setting and start your server.

> [!NOTE]
> The switch controls the `player_damage` entry in the `server_config.sii` file in the `.local/share/American Truck Simulator` folder. After the installation it is on (`player_damage: true`).
