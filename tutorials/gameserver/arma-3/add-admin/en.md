---
slug: "add-admin"
language: "en"
title: "How to Add an Admin to Your Arma 3 Server"
description: "Add an admin to an Arma 3 server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["arma-3"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Admin"
sort: 1
related: ["gameserver/arma-3/add-mods", "gameserver/arma-3/add-savegame", "gameserver/arma-3/create-backup", "gameserver/arma-3/download-savegame"]
---

Arma 3 offers two ways to grant admin rights: an **admin password** that lets any player who knows it log in, and a **fixed admin list** of SteamID64s that works without a password at all. You set both in the dashboard of your server in the **Config Editor**. The values are stored in the `server.cfg` of your server.

> [!TIP]
> Here you can find a guide on how to find your [SteamID64](/tutorials/gameserver/steamid64-find-out).

## Set up admins in the Config Editor

1. **Stop the server**\
   Stop your server via the dashboard. The `server.cfg` is only read on server start.

2. **Open the Config Editor**\
   Navigate to the **Config Editor** in the dashboard.

3. **Set the admin password**\
   In the **General** section, enter a password in the **Admin password** field. Every player who knows this password can log in as admin in the game.

   > [!WARNING]
   > Never use the same password for the **Admin password** as for the **Server password**. Otherwise every player who joins your server automatically gets admin rights as well.

4. **Add fixed admins**\
   In addition you can grant players permanent admin rights. Switch to the **Players and permissions** area, enter the player's SteamID64 in the **Admins without password** list and click **Add**. For more admins, repeat this step.

   These players can later log in as admin without a password.

5. **Start the server**\
   Save the settings and start your server.

## Structure of the entries

In the `server.cfg` the entries look like this:

```text
passwordAdmin = "yourAdminPassword";
admins[] = {"76561198012345678", "76561198087654321"};
serverCommandPassword = "yourCommandPassword";
```

| Entry | Field in the Config Editor | Meaning |
|-------|----------------------------|---------|
| `passwordAdmin` | **Admin password** | Password used for the admin login in the game |
| `admins[]` | **Admins without password** | List of SteamID64s that may log in as admin without a password |
| `serverCommandPassword` | **Server command password** (Expert mode) | Separate password for server-side commands issued through `serverCommand`, independent of the admin password. Only needed when your mission asks for it. |

> [!NOTE]
> The `admins[]` list only takes the **SteamID64** – a 17-digit number starting with `7656`. If you edit the `server.cfg` yourself via [SFTP](/tutorials/gameserver/establish-sftp-connection), separate each additional ID with a comma and wrap every ID in quotation marks.

## Log in as admin

1. **Join the server**\
   Connect to your server – see [Join Server](/tutorials/gameserver/arma-3/join-server).

2. **Open the chat**\
   Press the `/` key in the game to open the chat console.

3. **Log in**\
   If you are listed in `admins[]`, this is enough:

   ```text
   #login
   ```

   Otherwise you log in using the admin password:

   ```text
   #login yourAdminPassword
   ```

4. **Log out**\
   The following command ends the admin session again:

   ```text
   #logout
   ```

## Admin command overview

All commands are entered in the chat console.

| Command | Description |
|---------|-------------|
| `#login` or `#login <password>` | Log in as admin |
| `#logout` | End the admin session |
| `#missions` | Open the mission selection |
| `#mission <missionName>` | Switch directly to the given mission |
| `#restart` | Restart the current mission |
| `#reassign` | Restart the mission and send all players back to slot selection |
| `#lock` | Lock the server – nobody can join anymore |
| `#unlock` | Unlock the server again |
| `#kick <name/ID>` | Disconnect a player from the server |
| `#exec ban "<name/ID>"` | Ban a player – `#exec` requires quotation marks |
| `#shutdown` | Shut the server down |

> [!WARNING]
> `#shutdown` shuts the server down. Whether it starts again automatically depends on your settings – when in doubt, start it again via the dashboard.

> [!TIP]
> To learn how to remove players from your server and block them permanently, see [Kick & Ban Players](/tutorials/gameserver/arma-3/kick-ban-players).
