---
slug: "change-map"
language: "en"
title: "How to Change the Map of Your Rust Server"
description: "Change map on a Rust server"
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
short_title: "Change Map"
sort: 2
related: ["gameserver/rust/change-autosave-interval", "gameserver/rust/change-max-players", "gameserver/rust/change-seed", "gameserver/rust/change-server-description"]
---

The map setting determines which world Rust uses on your server.

> [!NOTE]
> In the **Map** field you choose between **Procedural map**, **Barren**, **Hapis Island**, **Savas Island** and **Craggy Island**. The **Procedural map** builds a map from **World size** and **Seed**, the others are fixed maps. Default: **Procedural map**.

> [!WARNING]
> After the next restart, Rust loads a different map without the previous buildings and boxes. So only change this value together with a wipe and create a backup first, see [Wipe the server](/tutorials/gameserver/rust/wipe-server).

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Change map**\
   In the **World and map** section, select the desired map in the **Map** field and save the setting.

4. **Restart the server**\
   Restart your server for the change to take effect.

> [!TIP]
> You load a map of your own via the **Custom map (URL)** field, see [Set Custom Map URL](/tutorials/gameserver/rust/set-custom-map-url).
