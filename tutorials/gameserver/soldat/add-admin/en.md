---
slug: "add-admin"
language: "en"
title: "How to Add an Admin to Your Soldat Server"
description: "Add an admin to a Soldat server"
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
short_title: "Add Admin"
sort: 1
related: ["gameserver/soldat/add-mods", "gameserver/soldat/create-backup", "gameserver/soldat/join-server", "gameserver/soldat/kick-ban-players"]
---

Admin permissions on a Soldat server work through two mechanisms: an **admin password** that any player can use to log in in the game, and a **permanent admin list** that stores IP addresses.

> [!NOTE]
> Soldat identifies admins by their **IP address**, not by a Steam ID or a player UUID. For the permanent admin list you therefore need the IP address of the player.

## Set the admin password

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter the password**\
   In the **General** category, enter your admin password in the **Admin password** field. The password may be at most 64 characters long and must not contain spaces or any of the characters `"`, `` ` ``, `#`, `;` and `\`.

4. **Restart the server**\
   Save the setting and restart your server.

> [!IMPORTANT]
> After the installation a default admin password is set. Replace it with your own before you share your server. The **Admin password** field must not be empty, and the password is case-sensitive.

> [!NOTE]
> On every start the dashboard writes the admin password into the `[NETWORK]` section of `soldat.ini` as `Admin_Password`. If you change `Admin_Password` directly in the file, the value is overwritten on the next start.

> [!WARNING]
> The admin password is not the game password. The game password (**Server password** field in the **Config Editor**) only controls who can join the server at all. Anyone who knows the admin password has full control over your server – only share it with people you trust.

## Log in as admin in the game

1. **Join the server**\
   Connect to your server. You can find out how under [Join Server](/tutorials/gameserver/soldat/join-server).

2. **Open the chat**\
   Open the chat in the game.

3. **Log in**\
   Enter the following command with your admin password:

   ```text
   /adminlog YourAdminPassword
   ```

   Example:

   ```text
   /adminlog Rxz12F
   ```

4. **Use commands**\
   The admin commands are now available to you in the chat – all of them start with a `/`.

> [!NOTE]
> Logging in with `/adminlog` only applies to the current session. After reconnecting you have to log in again. Anyone who should be an admin permanently belongs in the admin list.

## Permanent admins through the admin list

Permanent admins are kept in the file `remote.txt` in the main directory of your server. It contains **one IP address per line**, optionally followed by a comment.

### Add an admin in the game

1. **Log in as admin**\
   Log in with `/adminlog` as described above.

2. **Add the player**\
   Enter the following command in the chat with the player's name:

   ```text
   /adm <player name>
   ```

   The server looks up the player's IP address itself and adds it to `remote.txt`.

   If you already know the IP address, you can also add it directly – the player does not need to be on the server for this:

   ```text
   /admip <IP address>
   ```

### Add an admin through the file

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Open remote.txt**\
   Open the file `remote.txt` in the main directory of your server via [SFTP](/tutorials/gameserver/establish-sftp-connection). If it does not exist yet, create it.

3. **Enter IP addresses**\
   Enter one IPv4 address per line. You can add a comment after it:

   ```text
   127.0.0.1 [!] Host
   169.254.169.254 [!] Second entry
   ```

4. **Start the server**\
   Save the file and start your server.

### Remove an admin

```text
/unadm <IP address>
```

> [!NOTE]
> The documentation also mentions the command `/deadm` for the same purpose. If one of the two variants does not work on your server, try the other one – or remove the line directly from `remote.txt`. Using the file always works.

## Remote admin console

Soldat comes with a remote admin console that lets you run the same commands from outside the game. It runs over **TCP on the same port as the game** – in other words on your Game Port. How many admins may be connected at the same time is set by `MaxAdminConnections` in `server.ini`.

> [!IMPORTANT]
> Anyone who knows your admin password can control your server completely – choose a long, unique password and, if in doubt, use the console in your **dashboard**.

## Restrict admins

To stop logged-in admins from running certain commands, Soldat has a locked mode. It is enabled with the startup parameter `-lock 1`. Admins can then no longer use `/loadcon`, `/password` and `/maxplayers`.

> [!NOTE]
> EmeraldHost sets the startup parameters of your server, you cannot change them yourself. You therefore cannot turn on the locked mode yourself.

## Important admin commands

| Command | Description |
|---------|-------------|
| `/adminlog <password>` | Log in as admin |
| `/adm <player name>` | Add a player to the admin list permanently |
| `/admip <IP address>` | Add an IP address to the admin list permanently |
| `/unadm <IP address>` | Remove an entry from the admin list |
| `/map <map name>` | Switch to a specific map |
| `/nextmap` | Switch to the next map in the rotation |
| `/restart` | Restart the round |
| `/gamemode 0-6` | Change the game mode |
| `/friendlyfire 0/1` | Turn friendly fire off or on |
| `/respawntime <seconds>` | Set the respawn time |
| `/say <text>` | Send a message to all players |
| `/addbot <bot name>` | Add a bot |
| `/addbot<team ID> <bot name>` | Put a bot into a specific team, e.g. `/addbot2 Terminator` |

> [!TIP]
> **Game modes**\
> `0` Deathmatch, `1` Pointmatch, `2` Teammatch, `3` Capture the Flag, `4` Rambomatch, `5` Infiltration, `6` Hold the Flag

> [!NOTE]
> The team ID is attached directly to the command, so there is no space in between. The bot name is the bot's file name without path and without extension and is case-sensitive.

> [!TIP]
> You set the game mode, friendly fire and respawn time permanently in the **Config Editor** in the **Game mode and rules** category (fields **Game mode**, **Friendly fire** and **Respawn time (ticks)**). They then apply on every start.

> [!TIP]
> To learn how to remove players from the server as an admin, see [Kick & Ban Players](/tutorials/gameserver/soldat/kick-ban-players).
