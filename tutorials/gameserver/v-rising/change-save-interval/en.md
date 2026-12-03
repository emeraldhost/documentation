---
slug: "change-save-interval"
language: "en"
title: "How to Change the Save Interval on Your V Rising Server"
description: "Change save interval on a V Rising server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["v-rising"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Save Interval"
sort: 7
related: ["gameserver/v-rising/add-savegame", "gameserver/v-rising/change-game-settings", "gameserver/v-rising/change-server-description", "gameserver/v-rising/change-server-name"]
---

You can configure how often and how many automatic saves the server creates.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Adjust save settings**\
   Under **Server and saving**, adjust the following fields:

   | Field | Description |
   |-------|-------------|
   | **Auto save every** | Time in seconds between automatic saves (default: `600`, i.e. 10 minutes, allowed `1` to `3600`) |
   | **Kept saves** | How many older saves the server keeps before it deletes the oldest ones (default: `50`, allowed `0` to `200`) |

4. **Restart the server**\
   Save the settings and restart your server.
