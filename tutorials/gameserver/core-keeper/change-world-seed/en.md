---
slug: "change-world-seed"
language: "en"
title: "How to Change the World Seed on Your Core Keeper Server"
description: "Change world seed on a Core Keeper server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["core-keeper"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change World Seed"
sort: 10
related: ["gameserver/core-keeper/change-world-index", "gameserver/core-keeper/change-world-mode", "gameserver/core-keeper/create-backup", "gameserver/core-keeper/download-savegame"]
---

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter world seed**\
   Enter the desired seed (`0` to `2147483647`) in the **Seed** field in the **World** section. With `0` the server picks a random seed.

4. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> The seed is only used when creating a new world. Changing it on an existing world has no effect. For a new world, enter a new [world index](/tutorials/gameserver/core-keeper/change-world-index).
