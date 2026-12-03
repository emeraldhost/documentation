---
slug: "change-world-seed"
language: "en"
title: "How to Change the World Seed of Your FOUNDRY Server"
description: "Change the world seed on a FOUNDRY server"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["foundry"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change World Seed"
sort: 5
related: ["gameserver/foundry/change-server-name", "gameserver/foundry/change-world-name", "gameserver/foundry/create-backup", "gameserver/foundry/enable-server-list"]
---

The seed determines how a newly generated world looks. The same seed gives the same map. You can adjust the value in the **Config Editor** of your server.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Change seed**\
   In the **World** group, enter the desired value in the **Seed** field and save the setting. Only digits are allowed, the default is `42938743982`.

4. **Restart the server**\
   Restart your server for the change to take effect.

> [!WARNING]
> Changing the seed only affects newly generated worlds. Existing worlds keep their original seed. For a new world with the new seed, also change the [world name](/tutorials/gameserver/foundry/change-world-name).
