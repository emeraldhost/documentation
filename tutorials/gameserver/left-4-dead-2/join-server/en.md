---
slug: "join-server"
language: "en"
title: "How to Join Your Left 4 Dead 2 Server"
description: "Join a Left 4 Dead 2 server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["left-4-dead-2"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Join Server"
sort: 4
related: ["gameserver/left-4-dead-2/add-admin", "gameserver/left-4-dead-2/add-mods", "gameserver/left-4-dead-2/create-backup", "gameserver/left-4-dead-2/kick-ban-players"]
---

Left 4 Dead 2 is built around lobbies. The most reliable ways onto your own server are a **direct connection** through the game console or the **Steam favorites**.

> [!IMPORTANT]
> For players to be able to join directly, the **Lobby connect only** switch in the **Config Editor** has to be turned off (in the `server.cfg`: `sv_allow_lobby_connect_only 0`). Your server is already set up like this after the installation. If the switch is turned on, joining is only possible through a matchmaking lobby and every direct connection fails. How to check it is described below.

## Find connection details

> [!NOTE]
> You can find the **IP address** and the **Game Port** of your server in the **dashboard** of your server. Left 4 Dead 2 uses the same port for gameplay and for server queries – there is **no separate Query Port**.

> [!WARNING]
> Always enter the **Game Port** from the dashboard. Port `27005` is the local client port of your game and must not be used as a server address.

## Allow direct connections on the server

The installation creates the `server.cfg` with the line `sv_allow_lobby_connect_only 0`, so direct connections are allowed from the start. If you changed the setting, this is how you set it back:

1. **Open the dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enable direct connections**\
   In the **Players and lobby** section, turn off the **Lobby connect only** switch.

   > [!NOTE]
   > The switch controls the value `sv_allow_lobby_connect_only` in the `server.cfg`. The engine describes it as follows: if it is set to `1`, players may only join the server from a matchmaking lobby and may not connect directly.

4. **Restart the server**\
   Save the setting and restart your server.

## Enable the developer console in the game

The console is disabled by default in Left 4 Dead 2.

1. **Start Left 4 Dead 2**\
   Launch the game and wait for the main menu to load.

2. **Open the settings**\
   Open the **Options** and switch to **Keyboard/Mouse**.

3. **Enable the console**\
   Enable the **Developer Console** there.

## Connect through the game console

1. **Open the console**\
   Press `~` in the game to open the console.

2. **Connect**\
   Enter the following command:

   ```text
   connect IP:Port
   ```

   > [!TIP]
   > **Example**
   >
   > ```text
   > connect 169.254.169.254:27015
   > ```
   >
   > Use the IP address and the Game Port from your dashboard here.

## Via Steam favorites

1. **Open Steam**\
   Open the Steam client.

2. **Open the server browser**\
   Click on **View** in the top left and select **Game Servers**.

3. **Add the server**\
   Click on the **Favorites** tab and then on **+** at the bottom right.

4. **Enter the server address**\
   Enter the IP address and the Game Port of your server and confirm.

5. **Join**\
   Select the server and connect. The server then also appears in the favorites section inside the game.

> [!NOTE]
> **Server does not show up in the public server list?**\
> The direct connection via IP and port and the Steam favorites still work. To make it easier for your friends to find the server, you can enter the ID of your Steam group in the **Steam group (ID)** field in the **Players and lobby** section of the **Config Editor**. Members then see the server among their group servers.
