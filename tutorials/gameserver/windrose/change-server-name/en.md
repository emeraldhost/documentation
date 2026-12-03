---
slug: "change-server-name"
language: "en"
title: "How to Change the Server Name on Your Windrose Server"
description: "Change server name on a Windrose server"
tags: []
date: "2026-04-14"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["windrose"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Server Name"
sort: 3
related: ["gameserver/windrose/add-savegame", "gameserver/windrose/change-max-players", "gameserver/windrose/change-world-settings", "gameserver/windrose/create-backup"]
---

You can change the display name of your server that players see in the game.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Change server name**\
   In the **General** section, enter the desired name in the **Server name** field and save the setting. The name can be up to 64 characters long.

4. **Restart the server**\
   Restart your server for the change to take effect.

> [!NOTE]
> On every start, the dashboard writes the name as `ServerName` into the file `/R5/ServerDescription.json`. A change made directly in the file is therefore overwritten on the next start.
