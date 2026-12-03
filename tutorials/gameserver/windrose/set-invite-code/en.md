---
slug: "set-invite-code"
language: "en"
title: "How to Set the Invite Code on Your Windrose Server"
description: "Set the invite code on a Windrose server"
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
short_title: "Set Invite Code"
sort: 9
related: ["gameserver/windrose/enable-direct-connection", "gameserver/windrose/join-server", "gameserver/windrose/set-island-id", "gameserver/windrose/set-note"]
---

Players need the invite code to find your server in the game. You set a code of your own in the dashboard in the **Config Editor**.

> [!NOTE]
> The invite code must be at least 6 characters long, can have up to 32 characters and may only contain the characters `0-9`, `a-z` and `A-Z`. It is case-sensitive. If you do not set a code of your own, the server generates one on start and keeps it on later starts as well.

## Via the dashboard

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Set invite code**\
   In the **Connection** section, enter the desired code in the **Invite code** field and save the setting. If you leave the field empty, the server uses its automatically generated code.

4. **Restart the server**\
   Restart your server for the change to take effect.

## Via the config file

In the file `/R5/ServerDescription.json` the code is stored in the `InviteCode` entry. The dashboard rewrites this entry from the **Invite code** field on every start. If you change the code directly in the file, it is overwritten on the next start. That is why you always change the code in the **Config Editor**.

> [!TIP]
> If you have not set a code of your own, you find the automatically generated code after the first start in the `InviteCode` entry of the file `/R5/ServerDescription.json`. Open it via [SFTP](/tutorials/gameserver/establish-sftp-connection) or in the **File Browser** of the dashboard.
