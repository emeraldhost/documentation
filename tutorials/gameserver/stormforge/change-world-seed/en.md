---
slug: "change-world-seed"
language: "en"
title: "How to Change the World Seed of Your Stormforge Server"
description: "Enter the world seed of your Stormforge server in the Config Editor and make it take effect with a new world."
tags: []
date: "2026-11-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["stormforge"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change World Seed"
sort: 4
related: ["gameserver/stormforge/reset-world", "gameserver/stormforge/change-world-settings", "gameserver/stormforge/create-backup", "gameserver/stormforge/download-savegame"]
---

The world seed is the basis of world generation. You set it in the dashboard in the **Config Editor** in the **Seed** field. In the game, seeds are case sensitive, so enter a seed exactly as you received it.

> [!WARNING]
> The seed is only used when a new world is generated. A new seed does not rebuild an existing world. For it to take effect you need a new world, see [Reset World](/tutorials/gameserver/stormforge/reset-world).

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter the seed**\
   In the **World** section, enter your seed in the **Seed** field (at most 64 characters), for example `Smaragdkueste`.

4. **Save**\
   Click **Review and save** and choose **Keep stopped**. The server is stopped and the seed is written into the `settings.json` file.

5. **Have a new world generated**\
   Now follow the guide [Reset World](/tutorials/gameserver/stormforge/reset-world), your server is already stopped for it. On the start at the end of that guide, the server generates a new world with your seed.

> [!NOTE]
> As shipped, the seed is empty. You can also leave the field empty.

> [!TIP]
> The **Seed** field writes the `seed` key in the `worldSettings` block of the `settings.json` file. If you edit the file by hand instead, make sure it stays valid JSON. What happens with a faulty `settings.json` is described in [Change World Settings](/tutorials/gameserver/stormforge/change-world-settings).
