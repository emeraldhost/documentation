---
slug: "change-max-players"
language: "en"
title: "How to Change the Maximum Players and Reserved Slots on Your Squad 44 Server"
description: "Change maximum players and reserved slots on a Squad 44 server"
tags: []
date: "2026-04-28"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["squad-44"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Max Players"
sort: 3
related: ["gameserver/squad-44/allow-team-change", "gameserver/squad-44/become-admin", "gameserver/squad-44/change-server-name", "gameserver/squad-44/create-backup"]
---

You can adjust the maximum number of concurrent players as well as the number of reserved slots for admins and whitelisted players.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Adjust values**\
   In the **General** section, enter the desired values in the following fields:
   - **Maximum players**: the maximum number of concurrent players (`1` to `100`, default `60`).
   - **Reserved slots**: the number of slots kept free for admins and players with a reservation (`0` to `100`, default `0`).

4. **Restart the server**\
   Save the settings and restart your server.

> [!NOTE]
> Reserved slots are included in the total **Maximum players** count. Example: 80 maximum players with 5 reserved slots means 75 regular players can join, the remaining 5 slots are available only to admins and whitelisted players.
