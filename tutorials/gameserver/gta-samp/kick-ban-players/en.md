---
slug: "kick-ban-players"
language: "en"
title: "How to Kick and Ban Players on Your GTA San Andreas Server"
description: "Kick and ban players on a GTA San Andreas server"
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
short_title: "Kick & Ban Players"
sort: 5
related: ["gameserver/gta-samp/add-admin", "gameserver/gta-samp/add-mods", "gameserver/gta-samp/create-backup", "gameserver/gta-samp/join-server"]
---

You remove players via **RCON** – either in the game through the chat or through the external remote console.

> [!NOTE]
> You have to be logged in as an RCON admin to do this. See [Add Admin](/tutorials/gameserver/gta-samp/add-admin).

## Find the player ID

Kick and ban work with the **player ID**, not with the name.

1. **Open the chat**\
   Press `T` in the game to open the chat.

2. **List the players**\
   Show all connected players with their ID, name, IP address and ping:

   ```text
   /rcon players
   ```

3. **Note the ID**\
   Note the ID of the player – and for a planned ban also their IP address.

> [!IMPORTANT]
> The player ID is only a temporary slot. As soon as a player leaves the server, the same ID can immediately be assigned to somebody else. Always request the list again right before kicking or banning, otherwise you hit the wrong player.

## Kick a player

```text
/rcon kick 3
```

The player is disconnected from the server and can rejoin immediately.

## Ban a player

```text
/rcon ban 3
```

The player is kicked from the server and locked out.

> [!WARNING]
> The ban is applied to the **IP address**, even though you pass a player ID. There is no ban based on the player name or an account. With changing IP addresses a banned player can therefore come back – and on shared connections you may lock out several people at once.

## Ban an IP address directly

```text
/rcon banip 169.254.169.254
```

This locks out an IP address even when the player is not currently connected. Wildcards are accepted, so entire ranges can be blocked:

```text
/rcon banip 123.45.67.*
```

## Lift a ban

```text
/rcon unbanip 169.254.169.254
```

## Command overview

| Command | Description |
|---------|-------------|
| `/rcon players` | List all connected players with ID, name, IP address and ping |
| `/rcon kick <ID>` | Disconnect a player from the server |
| `/rcon ban <ID>` | Lock a player out (applied to their IP address) |
| `/rcon banip <IP>` | Ban an IP address, wildcards allowed |
| `/rcon unbanip <IP>` | Lift the ban for an IP address |
| `/rcon reloadbans` | Reload the ban list |

## Edit the ban list on the Players page

You can also see and edit the banned IP addresses on the **Players** page of your dashboard.

1. **Open the Players page**\
   Open your server's dashboard and click **Players** in the left sidebar.

2. **Ban an IP address**\
   Click **Add player** at the top, enter the player's IP address as `/rcon players` shows it in the **Player ID** field and choose the list **Banned IP addresses** under **Where to?**.

3. **Lift a ban**\
   Open the **Banned IP addresses** list and remove the IP address via the menu (**…**) in its row.

4. **Restart the server**\
   The changes apply after the next restart of your server.

To learn how the page works in detail, see [Manage players](/tutorials/gameserver/manage-players).

## Edit the ban list via SFTP

All bans are written to the file `samp.ban` in the main directory of your server. Among other things it contains the banned IP address as well as the date, time and the name or reason of the ban.

1. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

2. **Edit the file**\
   Open the file `samp.ban` in the main directory and remove or add the entries you want.

3. **Reload the list**\
   Afterwards run the following command in the game:

   ```text
   /rcon reloadbans
   ```

> [!WARNING]
> After editing the ban file manually, `reloadbans` is mandatory. Without that command the running server keeps using the old list and may overwrite your changes again.
