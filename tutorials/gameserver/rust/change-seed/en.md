---
slug: "change-seed"
language: "en"
title: "How to Change the Seed of Your Rust Server"
description: "Change server seed on a Rust server"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-30"
cta: "gameserver"
product_keys: ["rust"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Seed"
sort: 4
related: ["gameserver/rust/change-map", "gameserver/rust/change-max-players", "gameserver/rust/change-server-description", "gameserver/rust/change-server-name"]
---

The seed determines which world is generated on your server.

> [!NOTE]
> The seed is a number with up to 10 digits. The same seed and the same **World size** give the same map. With `0` your server keeps its current seed. If you have entered a **Custom map (URL)**, the seed is not used.

> [!WARNING]
> Changing the seed on an existing save has no effect, it only applies when a new map is generated. To do so, wipe your server on the **Worlds** page, see [Wipe the server](/tutorials/gameserver/rust/wipe-server). The wipe deletes the map and player data.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Change seed**\
   In the **World and map** section, enter the desired value in the **Seed** field and save the setting.

4. **Restart the server**\
   Restart your server for the change to take effect.
