---
slug: "join-server"
language: "en"
title: "How to Join Your Soldat Server"
description: "Join a Soldat server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["soldat"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Join Server"
sort: 4
related: ["gameserver/soldat/add-admin", "gameserver/soldat/add-mods", "gameserver/soldat/create-backup", "gameserver/soldat/kick-ban-players"]
---

There are two ways onto your Soldat server: through the **server browser** in the game or through a **direct connection** with IP address and port. Both use the same port – Soldat has no separate Query Port.

## Find connection details

> [!IMPORTANT]
> To connect you need the **IP address** and the **Game Port** of your server. You find both in your server's **dashboard** in the header below your server's name and in the **Overview**. If your server has a game password, you also need that. You find it in the dashboard in the **Config Editor** in the **General** category in the **Server password** field.

## Connect directly via IP

The direct connection is the most reliable way onto your server, because it works independently of the public server list.

1. **Start Soldat**\
   Start Soldat on your PC and wait until the main menu has loaded.

2. **Open Join Game**\
   Select **Join Game** in the main menu.

3. **Enter the connection details**\
   Enter your server's details in the **IP**, **Port** and **Password** fields:

   ```text
   IP:       169.254.169.254
   Port:     <Game Port from the dashboard>
   Password: <game password, if set>
   ```

   > [!NOTE]
   > The **Password** field is the server's game password, not the admin password. If no game password is set on your server, leave the field empty.

4. **Connect**\
   Confirm your input and you land directly on your server.

## Via the server browser

1. **Open Join Game**\
   Start Soldat and select **Join Game** in the main menu.

2. **Fetch the server list**\
   Click **Request Servers**. Soldat then loads the list of internet and LAN servers.

3. **Select the server**\
   Look for your server by its name in the list and connect. You set the name in the **Config Editor** in the **Server name** field.

> [!WARNING]
> Your server only appears in the server browser if it registers with the lobby. You can read more about this below under [Show your server in the server list](#show-your-server-in-the-server-list). If you cannot find your server, use the direct connection – it always works.

## Via a shortcut or the command line

Soldat can connect directly to a server on startup. This works well for a desktop shortcut you hand to your fellow players.

1. **Use a startup parameter**\
   Append the following parameter to the shortcut of your Soldat client:

   ```text
   -join <IP address> <Game Port> <password>
   ```

2. **Alternatively, use a soldat address**\
   Instead of the individual parameters you can also pass a complete address:

   ```text
   -joinurl soldat://<IP address>:<Game Port>/<password>
   ```

> [!NOTE]
> Port and password are optional. If you leave them out, Soldat falls back to fixed default values and therefore usually does not end up on your server – so always enter the Game Port from your **dashboard**.

## Show your server in the server list

For your server to show up in the server browser, it has to register with the lobby. This is controlled by the `Lobby_Register` setting in the `[NETWORK]` section of `soldat.ini`. In the default file it is already set to `1`. If your server does not show up in the list, check the value:

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Open soldat.ini**\
   Open the file `soldat.ini` in the main directory of your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Check the lobby entry**\
   The `[NETWORK]` section must contain:

   ```text
   Lobby_Register=1
   ```

4. **Start the server**\
   Save the file and start your server.

> [!NOTE]
> The dashboard writes the `Lobby_IP` entry in the same section itself on every start. Do not change it, your change would be overwritten on the next start.

## Which ports does Soldat use?

> [!NOTE]
> A Soldat server uses its Game Port in several ways:
>
> | Port | Protocol | Purpose |
> |------|----------|---------|
> | **Game Port** | UDP | Gameplay – this is the port you enter when joining |
> | **Game Port** | TCP | Remote admin console |
> | **Game Port + 10** | TCP | Transfer of maps, scenery and textures to the players |
>
> There is no separate Query Port. You can see which ports apply to your server in the **dashboard**. The dashboard writes the Game Port into `soldat.ini` as `Port` on every start, you cannot change it.

> [!TIP]
> If players get onto the server but do not download your custom maps, check the setting for file downloads. You can find more about this under [Add Mods](/tutorials/gameserver/soldat/add-mods).
