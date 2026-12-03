---
slug: "edit-config-files"
language: "en"
title: "How to Edit the Configuration Files on Your SCP: Secret Laboratory Server"
description: "Edit the configuration files on a SCP: Secret Laboratory server"
tags: []
date: "2026-08-24"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["scp-secret-laboratory"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Edit Config Files"
sort: 5
related: ["gameserver/scp-secret-laboratory/configure-friendly-fire", "gameserver/scp-secret-laboratory/create-backup", "gameserver/scp-secret-laboratory/get-server-verified", "gameserver/scp-secret-laboratory/install-exiled-plugins"]
---

On SCP: Secret Laboratory, the server configuration is stored in text files. You change the most important settings conveniently in the **Config Editor** of the dashboard, everything else directly in the files. This guide shows you which settings the Config Editor offers, where the files are located, which file is responsible for what, and how to make changes safely.

## Settings in the Config Editor

1. **Open the Config Editor**\
   Open the dashboard of your server and navigate to the **Config Editor**.

2. **Adjust the values**\
   Adjust the fields you want to change (see the table below).

3. **Save**\
   Click **Review and save** and choose whether your server should be restarted.

| Field | Section | Key in `config_gameplay.txt` |
|-------|---------|------------------------------|
| **Server name** | General | `server_name` – see [Change server name](/tutorials/gameserver/scp-secret-laboratory/change-server-name) |
| **Maximum players** | General | `max_players` (`1` to `100`, default `20`) – see [Change max players](/tutorials/gameserver/scp-secret-laboratory/change-max-players) |
| **Player list title** | General | `player_list_title` |
| **Server info (Pastebin ID)** | General | `serverinfo_pastebin_id` – see [Set up server info](/tutorials/gameserver/scp-secret-laboratory/set-up-server-info) |
| **Contact email** | General | `contact_email` – see [Get your server verified](/tutorials/gameserver/scp-secret-laboratory/get-server-verified) |
| **Friendly fire** | Gameplay | `friendly_fire` – see [Configure friendly fire](/tutorials/gameserver/scp-secret-laboratory/configure-friendly-fire) |
| **Tick rate** (Expert mode) | Server | `server_tickrate` (`30` to `120`, default `60`) |
| **Automatic updates** | Server | No key in the file: when switched on, your server fetches the latest server version on every start |

You only see the **Tick rate** field once you switch to **Expert mode** in the **Config Editor**. There you also find many more keys of `config_gameplay.txt` under **More settings** that have no field of their own.

You maintain the entries of the whitelist and the reserved slots via SFTP in the files `UserIDWhitelist.txt` and `UserIDReservedSlots.txt` in the same port folder, see [Set up whitelist](/tutorials/gameserver/scp-secret-laboratory/set-up-whitelist) and [Set up reserved slots](/tutorials/gameserver/scp-secret-laboratory/set-up-reserved-slots).

> [!NOTE]
> The Config Editor automatically works in the folder of your current game port. You only need to look up the port folder when you edit a file via SFTP.

## Where are the configuration files?

All game configuration files are located in the following directory – replace `<Port>` with the game port of your server:

```text
/.config/SCP Secret Laboratory/config/<Port>/
```

You can find the game port in the dashboard under **Overview**.

> [!WARNING]
> The game port is assigned automatically. Because of this, multiple port folders can exist under `/.config/SCP Secret Laboratory/config/`, for example from a previous port assignment. The server only reads the folder whose name matches the current game port – changes made in an old port folder have no effect. Always check the current game port in the **Overview** of the dashboard before making changes.

## Which file does what?

| File | Purpose |
|------|---------|
| `config_gameplay.txt` | Gameplay settings of the server, e.g. game rules and round behavior |
| `config_remoteadmin.txt` | Ranks and permissions – see [Assign ranks](/tutorials/gameserver/scp-secret-laboratory/assign-ranks) |
| `UserIDWhitelist.txt` | Whitelisted players – see [Set up whitelist](/tutorials/gameserver/scp-secret-laboratory/set-up-whitelist) |

> [!NOTE]
> Plugin configurations are not stored in this directory. EXILED keeps its plugin configs under `/.config/EXILED/Configs/` – see the guide [Install EXILED plugins](/tutorials/gameserver/scp-secret-laboratory/install-exiled-plugins) for more details.

## File format

Settings are written in the format `key: value`, one setting per line. Lines starting with `#` are comments and are ignored by the server:

```text
# This line is a comment
friendly_fire: false
```

Only change the value after the colon and leave the key name untouched.

## Edit a configuration file

> [!IMPORTANT]
> Always stop your server before editing a configuration file. This is the only way to make sure the server reliably applies your changes on the next start.

1. **Find out the game port**\
   Open the dashboard of your server and note the game port shown under **Overview**.

2. **Stop the server**\
   Stop your server via the dashboard.

3. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

4. **Open the configuration file**\
   Navigate to the following directory – replace `<Port>` with your game port – and open the file you want to edit:

   ```text
   /.config/SCP Secret Laboratory/config/<Port>/
   ```

5. **Make your changes**\
   Adjust the values you want to change using the `key: value` format and save the file.

6. **Start the server**\
   Start your server via the dashboard. The changes only take effect with this start.

> [!NOTE]
> The safe way is a restart via the dashboard. Many changes can also be applied without a restart using the console command `config reload`, some of them only take effect in the next round – see [Use console commands](/tutorials/gameserver/scp-secret-laboratory/use-console-commands#reload-the-configuration-without-a-restart).
