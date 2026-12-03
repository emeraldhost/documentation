---
slug: "change-game-id"
language: "en"
title: "How to Change the Game ID on Your Core Keeper Server"
description: "Change Game ID on a Core Keeper server"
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
short_title: "Change Game ID"
sort: 6
related: ["gameserver/core-keeper/ban-players", "gameserver/core-keeper/change-content-bundle", "gameserver/core-keeper/change-server-name", "gameserver/core-keeper/change-world-index"]
---

The Game ID is the unique identifier of your server. Players need it to join the server.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter Game ID**\
   Enter the desired ID in the **Game ID** field in the **General** section.

4. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> The Game ID must be **15 to 28 characters** long and may only contain letters and numbers. The following characters are **not** allowed: `I`, `l`, `Y`, `y`, `x`, `0`, `O`, `o`. An invalid ID cannot be saved. If the field stays empty, the server creates a new ID on startup.
