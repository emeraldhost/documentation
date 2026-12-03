---
slug: "change-autosave-interval"
language: "en"
title: "How to Change the Autosave Interval of Your Rust Server"
description: "Change autosave interval on a Rust server"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["rust"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Autosave Interval"
sort: 1
related: ["gameserver/rust/change-map", "gameserver/rust/change-max-players", "gameserver/rust/change-seed", "gameserver/rust/change-server-description"]
---

The autosave interval determines how often your server automatically saves the world.

> [!NOTE]
> You enter the interval in seconds, values from 60 to 3600 are allowed. Default: 60.

> [!TIP]
> Shorter intervals mean less loss on a crash, but may cause brief lag spikes.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Change autosave interval**\
   In the **Server and performance** section, enter the desired value in seconds in the **Auto save every** field and save the setting.

4. **Restart the server**\
   Restart your server for the change to take effect.
