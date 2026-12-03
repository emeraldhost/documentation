---
slug: "change-autosave"
language: "en"
title: "How to Change the Autosave Interval on Your FOUNDRY Server"
description: "Change the autosave interval on a FOUNDRY server"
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
short_title: "Change Autosave"
sort: 1
related: ["gameserver/foundry/change-max-players", "gameserver/foundry/change-server-name", "gameserver/foundry/change-world-name", "gameserver/foundry/change-world-seed"]
---

FOUNDRY saves the game state automatically at regular intervals. The interval can be adjusted directly via the dashboard.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Set the interval**\
   In the **Server** group, enter the desired value in seconds in the **Auto save every** field (e.g. `300` for 5 minutes). Values from `60` to `86400` are allowed, the default is `300`.

4. **Restart the server**\
   Save the setting and restart your server.

> [!TIP]
> A short interval saves more often but can cause brief lag spikes on larger factories. A very long interval increases the risk of losing progress. `300` (5 minutes) is a good compromise.
