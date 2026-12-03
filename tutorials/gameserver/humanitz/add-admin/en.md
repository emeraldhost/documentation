---
slug: "add-admin"
language: "en"
title: "How to Add an Admin to Your HumanitZ Server"
description: "Add an admin to a HumanitZ server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["humanitz"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Admin"
sort: 1
related: ["gameserver/humanitz/add-savegame", "gameserver/humanitz/create-backup", "gameserver/humanitz/download-savegame", "gameserver/humanitz/join-server"]
---

HumanitZ works with an **admin password**: you set it in the **Config Editor** of your dashboard, and whoever enters it in the game with a chat command gets admin rights. There is currently no working admin list based on SteamIDs.

> [!WARNING]
> Everyone who knows the admin password has full admin rights on your server. Only share it with people you trust and use a different password than your server and RCON password.

## Set the admin password

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter the password**\
   In the **General** section, enter the password you want in the **Admin password** field. Spaces and the characters `"` and `\` are not allowed.

4. **Restart the server**\
   Save the setting and restart your server.

> [!IMPORTANT]
> On every server start the dashboard writes the value of the **Admin password** field as `AdminPass` into the file `/HumanitZServer/GameServerSettings.ini`. If you change `AdminPass` directly in the file, your entry is overwritten on the next start. Therefore always change the password in the **Config Editor**.

## Unlock admin rights in the game

1. **Join the server**\
   Join your server. How to do that is described in [Join Server](/tutorials/gameserver/humanitz/join-server).

2. **Open the chat**\
   Open the chat in the game.

3. **Enter the command**\
   Enter the following command with your admin password:

   ```text
   /AdminAccess YourAdminPassword
   ```

4. **Use admin commands**\
   From now on the admin commands are available to you.

> [!NOTE]
> The unlock applies to the current session. After a lost connection or a server restart you enter the command again.

## Admin command overview

| Command | Description |
|---------|-------------|
| `/AdminAccess <password>` | Unlock admin rights |
| `/admintag` | Show or hide the admin tag in the chat |
| `/adminw` | Opens an admin interface for spawning items and changing some game settings |
| `/SuperAdmin` | Toggles free flight mode – while it is active you are invisible to other players |
| `/god` | Turn invulnerability on or off |
| `/SaveGame` | Saves the current savegame |
| `/Shutdown <seconds>` | Shuts the server down after the given time |

> [!WARNING]
> `/Shutdown` terminates the server process. Afterwards check in the dashboard whether your server is running and start it there if needed.

## AdminList.txt

The project folder can additionally contain a file `AdminList.txt` with one SteamID64 (NET ID) per line:

```text
/HumanitZServer/AdminList.txt
```

> [!IMPORTANT]
> According to the official documentation this file **currently has no function** – it is explicitly marked as not working there. Therefore grant admin rights exclusively through the **admin password** and `/AdminAccess`.

> [!TIP]
> Here you can find a guide on how to find a [SteamID64](/tutorials/gameserver/steamid64-find-out). The IDs of players who already joined your server can also be found in the file `/HumanitZServer/PlayerIDMapped.txt`, which maps the ID to the player name.

> [!TIP]
> To learn how to remove players from your server, see [Kick & Ban Players](/tutorials/gameserver/humanitz/kick-ban-players).
