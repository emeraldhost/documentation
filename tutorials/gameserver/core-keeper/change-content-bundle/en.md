---
slug: "change-content-bundle"
language: "en"
title: "How to Change the Content Bundle on Your Core Keeper Server"
description: "Change content bundle on a Core Keeper server"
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
short_title: "Change Content Bundle"
sort: 5
related: ["gameserver/core-keeper/add-savegame", "gameserver/core-keeper/ban-players", "gameserver/core-keeper/change-game-id", "gameserver/core-keeper/change-server-name"]
---

With content bundles you can enable additional content on your server.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor** and switch to **Expert mode**. Only there do you see the **Content bundles** field.

3. **Enter content bundles**\
   Enter the desired bundle name in the **Content bundles** field in the **World** section. To enable multiple bundles, separate the names with spaces. Only letters, numbers and spaces are allowed.

   > [!TIP]
   > **Example**
   >
   > ```text
   > GiantCicadaBossDungeon NatureBiomeCicadas GuaranteedOases
   > ```

4. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> Content bundles only apply to new worlds. An existing world does not get the content afterwards. To use the bundles, start a new world with a new [world index](/tutorials/gameserver/core-keeper/change-world-index). If the field stays empty, the server does not activate any extra content.
