---
slug: "add-admin"
language: "en"
title: "How to Add an Admin to Your GTA San Andreas Server"
description: "Add an admin to a GTA San Andreas server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["gta-samp"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Admin"
sort: 1
related: ["gameserver/gta-samp/add-mods", "gameserver/gta-samp/create-backup", "gameserver/gta-samp/join-server", "gameserver/gta-samp/kick-ban-players"]
---

SA-MP has **no admin system based on player IDs**. There is no admin file you add an ID to and no permission system with multiple levels. The only built-in administration feature is **RCON** – whoever knows the RCON password is an admin.

> [!NOTE]
> Graded admin levels, logging in with an account or commands such as `/setadmin` always come from the **gamemode**, not from the server itself. How to add admins there is documented by the respective gamemode.

## Set the RCON password

The dashboard writes the RCON password into `server.cfg` (entry `rcon_password`) on every start. If you change it directly in the file, it is overwritten again on the next start. You therefore change it in the **Config Editor**.

1. **Open dashboard**\
   Open the dashboard of your server and navigate to the **Config Editor**.

2. **Open Expert mode**\
   Switch to **Expert mode**. Only there do you see the **RCON password** field in the **Server** section.

3. **Enter the password**\
   Enter a password of your own in the **RCON password** field. It may be at most 32 characters long and must not contain spaces.

4. **Restart the server**\
   Save the setting and restart your server.

> [!IMPORTANT]
> The SA-MP server does not start with the value `changeme`. The dashboard therefore already sets a password during the installation. Still, set a secure password of your own.

> [!WARNING]
> The RCON password is not the server password. The RCON password gives anyone full control over your server – only share it with people you trust and use a different password than the join password of your server.

## Log in as admin in the game

1. **Join the server**\
   Connect to your server as usual. See [Join Server](/tutorials/gameserver/gta-samp/join-server).

2. **Open the chat**\
   Press `T` to open the chat.

3. **Log in**\
   Log in with your RCON password:

   ```text
   /rcon login your-secure-password
   ```

4. **Use commands**\
   After logging in you run RCON commands with a leading `/rcon`:

   ```text
   /rcon players
   ```

## Useful RCON commands

| Command | Description |
|---------|-------------|
| `/rcon players` | Lists all connected players with ID, name, IP address and ping |
| `/rcon say <text>` | Sends a message to all players |
| `/rcon hostname <name>` | Changes the displayed server name |
| `/rcon password <password>` | Sets a join password – `password 0` removes it again |
| `/rcon mapname <name>` | Changes the map name shown in the server browser |
| `/rcon gmx` | Restarts the gamemode and loads the next entry from your gamemode list |
| `/rcon changemode <gamemode>` | Switches the gamemode |
| `/rcon weather <id>` | Changes the weather |
| `/rcon gravity <value>` | Changes the gravity |
| `/rcon exit` | Shuts the server down |

> [!TIP]
> How to remove players from your server with RCON is described under [Kick and Ban Players](/tutorials/gameserver/gta-samp/kick-ban-players).

## External remote console

Besides the chat there is the external remote console. It lets you issue RCON commands without being in the game – there the commands are entered **without** the `/rcon` prefix.

Whether this external access is active is controlled by the following entry in `server.cfg`, which you edit via [SFTP](/tutorials/gameserver/establish-sftp-connection) or in the **Config Editor** in **Expert mode**:

```text
rcon 1
```

The server only reads the entry on start. Restart your server after a change.

> [!WARNING]
> An enabled external RCON access is reachable from the internet. Only use it with a strong password and turn it off when you do not need it.
