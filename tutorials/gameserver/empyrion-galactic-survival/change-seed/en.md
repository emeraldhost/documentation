---
slug: "change-seed"
language: "en"
title: "How to Change the Seed of Your Empyrion Server"
description: "Change seed on an Empyrion server"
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
short_title: "Change Seed"
sort: 5
related: ["gameserver/empyrion-galactic-survival/change-max-players", "gameserver/empyrion-galactic-survival/change-savegame-name", "gameserver/empyrion-galactic-survival/change-server-description", "gameserver/empyrion-galactic-survival/change-server-name"]
---

You can adjust the seed that is used to generate the world.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Change seed**\
   In the **Save game** section, enter a number from `1` to `9999999` in the **Seed** field and save the setting. The default is `1011345`.

4. **Restart the server**\
   Restart your server for the change to take effect.

> [!WARNING]
> Changing the seed on an existing save will not regenerate the world. To use a new seed, you need to create a new save, for example with a new name in the **Save name** field, see [Change Savegame Name](/tutorials/gameserver/empyrion-galactic-survival/change-savegame-name).
