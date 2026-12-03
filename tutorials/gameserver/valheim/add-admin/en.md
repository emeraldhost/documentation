---
slug: "add-admin"
language: "en"
title: "How to Add an Admin on Your Valheim Server"
description: "Add an admin on a Valheim server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["valheim"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Admin"
sort: 1
related: ["gameserver/valheim/download-savegame", "gameserver/valheim/install-bepinex", "gameserver/valheim/add-mods", "gameserver/valheim/add-savegame"]
---

Admins may use commands like `kick` and `ban` in game on your Valheim server. The server stores them in the file `adminlist.txt`, and each admin is identified by their player ID. The easiest way to add admins is the **Players** page of your dashboard.

## Find the Player ID

The player ID has the format `[Platform]_[ID]`. For Steam players, this is `Steam_` followed by the [SteamID64](/tutorials/gameserver/steamid64-find-out), the 17 digit number in their Steam profile link, e.g. `Steam_76561198012345678`. You can find the ID in two ways:

- In the in-game player list, which you open with `F2` while the player is on the server.
- In the server log, i.e. in the console of your dashboard, when the player connects. Without crossplay, the log shows only the SteamID64 without a prefix for Steam players.

Crossplay players on Xbox, PlayStation 5 or Nintendo Switch 2 do not have a SteamID64. For them you always need the ID from the player list or the server log.

## Add an Admin on the Players Page

1. **Open the Players page**\
   Open your server's dashboard and click **Players** in the left sidebar.

2. **Add the player**\
   Click **Add player** at the top and enter the SteamID64, the Steam profile link or the ID from the player list in the **Player ID** field.

3. **Choose the list**\
   Under **Where to?**, choose the list **Admins** and confirm.

4. **Restart the server**\
   Valheim only reads the list on start. Restart your server so the new admin gets their rights.

To learn how the page works in detail, see [Manage players](/tutorials/gameserver/manage-players).

## Add an Admin via SFTP

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open adminlist.txt**\
   Open the file `adminlist.txt` in the following directory:

   ```text
   /.config/unity3d/IronGate/Valheim/adminlist.txt
   ```

   The server creates this file automatically on its first start.

4. **Add the player ID**\
   Enter the player ID of the player who should become admin. Add one ID per line and copy it exactly as it appears in the player list (`F2`) or in the server log, including the prefix and upper and lower case:

   ```text
   Steam_76561198012345678
   Steam_76561198087654321
   ```

5. **Start the server**\
   Save the file and start your server.

> [!NOTE]
> For Steam players, the plain [SteamID64](/tutorials/gameserver/steamid64-find-out) without a prefix works too. Lines starting with `//` are comments and are ignored.

> [!NOTE]
> Changes to the admin list apply after the next restart of your server.
