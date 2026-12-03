---
slug: "join-server"
language: "en"
title: "How to Join Your Windrose Server"
description: "Join a Windrose server"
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
short_title: "Join Server"
sort: 8
related: ["gameserver/windrose/download-savegame", "gameserver/windrose/enable-direct-connection", "gameserver/windrose/set-invite-code", "gameserver/windrose/set-island-id"]
---

> [!NOTE]
> The direct connection via IP address and port is **disabled** by default. To enable it, see [Enable Direct Connection](/tutorials/gameserver/windrose/enable-direct-connection).

## Via invite code

To join your server, you need the [invite code](/tutorials/gameserver/windrose/set-invite-code) and – if set – the [server password](/tutorials/gameserver/windrose/set-server-password).

1. **Launch Windrose**\
   Start Windrose.

2. **Select Play**\
   Click **Play** in the main menu.

3. **Connect to server**\
   Select the **Connect to Server** option.

4. **Enter invite code**\
   Enter your server's invite code and click **Search**.

5. **Select server**\
   The found server is displayed on the right. Click the entry to connect.

6. **Enter password**\
   If the server has a password, enter it to join.

> [!NOTE]
> You can find your invite code in the dashboard in the **Config Editor** in the **Invite code** field in the **Connection** section. If you have not entered a code of your own there, the automatically generated code is stored in the file `/R5/ServerDescription.json`. The code is case-sensitive – pay attention to correct capitalization when entering it.

## Via direct connection (IP address)

> [!NOTE]
> **Prerequisite**\
> [Direct connection must be enabled](/tutorials/gameserver/windrose/enable-direct-connection).

1. **Launch Windrose**\
   Start Windrose.

2. **Select Play**\
   Click **Play** in the main menu.

3. **Connect to server**\
   Select the **Connect to Server** option.

4. **Enter IP address**\
   Enter the IP address and port of your server in the format `IP:Port` and confirm.

   > [!TIP]
   > **Example**
   >
   > ```text
   > 169.254.169.254:7777
   > ```
