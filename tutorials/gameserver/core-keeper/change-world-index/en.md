---
slug: "change-world-index"
language: "en"
title: "How to Change the World Index on Your Core Keeper Server"
description: "Change world index on a Core Keeper server"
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
short_title: "Change World Index"
sort: 8
related: ["gameserver/core-keeper/change-game-id", "gameserver/core-keeper/change-server-name", "gameserver/core-keeper/change-world-mode", "gameserver/core-keeper/change-world-seed"]
---

The world index determines which world is loaded. It must match the number of your world file (e.g. `0` for `0.world.gzip`).

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter world index**\
   Enter the desired number (`0` to `99`) in the **World index** field in the **World** section.

4. **Restart the server**\
   Save the setting and restart your server.

> [!TIP]
> **Example**\
> If your world file is named `3.world.gzip`, the world index must be `3`.

> [!NOTE]
> If there is no world for a number yet, the server starts a new world. The previous world is kept and can be loaded again later with its number.
