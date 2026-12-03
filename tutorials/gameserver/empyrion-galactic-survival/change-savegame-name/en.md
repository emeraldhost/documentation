---
slug: "change-savegame-name"
language: "en"
title: "How to Change the Savegame Name of Your Empyrion Server"
description: "Change savegame name on an Empyrion server"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["empyrion-galactic-survival"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Savegame Name"
sort: 4
related: ["gameserver/empyrion-galactic-survival/change-gamemode", "gameserver/empyrion-galactic-survival/change-max-players", "gameserver/empyrion-galactic-survival/change-seed", "gameserver/empyrion-galactic-survival/change-server-description"]
---

You can set which save is loaded by your server.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Change savegame name**\
   In the **Save game** section, enter the desired name in the **Save name** field and save the setting. Up to 20 letters, digits, `_` and `-` are allowed, the default is `NewGame_0`.

4. **Restart the server**\
   Restart your server for the change to take effect.

> [!NOTE]
> This value determines which savegame folder in `/Saves/Games/` is loaded. Changing it loads a different save or creates a new one, the old one is kept. For a new save, the **Game mode**, **Scenario** and **Seed** fields in the same section apply.

> [!TIP]
> You also find your saves in the dashboard under **Worlds**. There you switch the save, create new ones, rename them or upload and download them.
