---
slug: "enable-direct-connection"
language: "en"
title: "How to Enable Direct Connection on Your Windrose Server"
description: "Enable direct connection (UseDirectConnection) on a Windrose server"
tags: []
date: "2026-05-01"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["windrose"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Enable Direct Connection"
sort: 7
related: ["gameserver/windrose/create-backup", "gameserver/windrose/download-savegame", "gameserver/windrose/join-server", "gameserver/windrose/set-invite-code"]
---

With the `UseDirectConnection` option, players can connect directly via IP address and port without using the invite code. In the dashboard you turn it on with the **Direct connection** switch.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor** and switch to **Expert mode**. Only there you see the **Direct connection** switch.

3. **Turn on direct connection**\
   In the **Connection** section, turn on the **Direct connection** switch and save the setting. The **Config Editor** writes the value as `UseDirectConnection` into the file `/R5/ServerDescription.json`.

4. **Enter the server address**\
   Stop the server, connect via [SFTP](/tutorials/gameserver/establish-sftp-connection) and enter the IP address of your server in the `DirectConnectionServerAddress` entry of the file `/R5/ServerDescription.json`:

   ```text
   "DirectConnectionServerAddress": "169.254.169.254",
   ```

   > [!NOTE]
   > You do not need to adjust `DirectConnectionServerPort` and `DirectConnectionProxyAddress`. On every start, the dashboard sets the Game Port of your server as `DirectConnectionServerPort` and `0.0.0.0` as `DirectConnectionProxyAddress`. Changes to these entries are overwritten.

5. **Start the server**\
   Save the file and start your server.

## Join via direct connection

Once `UseDirectConnection` is enabled, players can connect to your server directly via its IP address.

1. **Start Windrose**\
   Launch Windrose.

2. **Select Play**\
   Click **Play** in the main menu.

3. **Connect to Server**\
   Select the **Connect to Server** option.

4. **Enter IP address**\
   Enter the IP address and port of your server in the format `IP:Port` and confirm.

   > [!TIP]
   > **Example**
   >
   > ```text
   > 169.254.169.254:7777
   > ```

> [!NOTE]
> When `UseDirectConnection` is enabled, players can still connect using the invite code. The direct connection via IP address and port is available as an additional option.
