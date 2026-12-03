---
slug: "change-max-players"
language: "en"
title: "How to Change the Maximum Player Count on Your Conan Exiles Server"
description: "Change maximum player count on a Conan Exiles server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["conan-exiles"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Max Players"
sort: 5
related: ["gameserver/conan-exiles/add-savegame", "gameserver/conan-exiles/change-map", "gameserver/conan-exiles/change-server-community", "gameserver/conan-exiles/change-server-name"]
---

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Adjust player count**\
   Enter the desired number in the **Maximum players** field. Values from 1 to 70 are allowed, the default is 40.

4. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> The value is passed to the server on every start and overwrites the `MaxPlayers` entry in `Game.ini`. Changing it directly in the file therefore has no effect.
