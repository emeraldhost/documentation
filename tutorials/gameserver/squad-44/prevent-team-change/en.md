---
slug: "prevent-team-change"
language: "en"
title: "How to Prevent Team Change on Your Squad 44 Server"
description: "Prevent team change on a Squad 44 server"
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
short_title: "Prevent Team Change"
sort: 9
related: ["gameserver/squad-44/force-team-balance", "gameserver/squad-44/join-server", "gameserver/squad-44/record-demos", "gameserver/squad-44/set-server-password"]
---

You can prevent players from switching into the team that already has more players. If you want to forbid team changes completely, use [Allow Team Change](/tutorials/gameserver/squad-44/allow-team-change) instead.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Adjust No change into the larger team**\
   In the **Teams** section, set the **No change into the larger team** switch:
   - On (default): players may not switch into the team that already has more players
   - Off: players may also switch into the larger team

   In the **Allowed team difference** field you set by how many players the teams may differ (`1` to `20`, default `3`). The field only applies when the switch is on.

4. **Restart the server**\
   Save the setting and restart your server.
