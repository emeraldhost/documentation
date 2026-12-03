---
slug: "use-rcon"
language: "en"
title: "How to Use RCON on Your Arma Reforger Server"
description: "Set up and use RCON on an Arma Reforger server"
tags: []
date: "2026-10-02"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["arma-reforger"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Use RCON"
sort: 11
related: ["gameserver/arma-reforger/configure-server", "gameserver/arma-reforger/kick-ban-players", "gameserver/arma-reforger/become-admin", "gameserver/arma-reforger/add-admin"]
---
With RCON (Remote Console) you can manage your server remotely without being in the game yourself – e.g. list, kick or ban players and restart the scenario. Arma Reforger uses the [BattlEye RCon protocol](https://www.battleye.com/downloads/BERConProtocol.txt) for this, which communicates over UDP.

## Enable RCON

RCON only starts when an RCON password is set.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter RCON password**\
   Switch to **Expert mode** and enter a password in the **RCON password** field in the **Security and RCON** section.

   > [!WARNING]
   > The RCON password must be at least 3 characters long, must not contain spaces and must not consist of numbers, + and - only. Without a valid password, RCON does not start.

4. **Restart the server**\
   Save the setting and restart your server.

> [!IMPORTANT]
> Treat the RCON password like an admin password and only share it with trusted people. Also choose a different password than your **Admin password**.

## RCON credentials

You need three pieces of information to connect:

- <b>Address</b><br>
  The IP address of your server (without port), e.g. `169.254.169.254`.

- <b>RCON port</b><br>
  You can find the RCON port in the dashboard on the **Network** page in the **Game ports** section. In the **Config Editor**, you see it in **Expert mode** in the **Server** area in the **RCON port** field. The port is assigned by us and cannot be changed.

- <b>Password</b><br>
  The password from the **RCON password** field in the **Config Editor** (in **Expert mode**).

> [!NOTE]
> The RCON address, port and password are written from the dashboard into `config.json` on every server start. If you change `address`, `port` or `password` in the `"rcon"` section directly in the file, these values are overwritten on the next start. Therefore, always change the password in the dashboard.

## Set RCON permissions

After the installation, RCON on your server is set to the `monitor` permission. This only lets you run commands that do not change the server's state, e.g. `#players`. If you also want to kick or ban players over RCON, change the permission to `admin`. You do this in the **Config Editor** with the **RCON permission** field, which writes the `permission` entry in the `"rcon"` section of `config.json`.

| Option in **RCON permission** | Entry in the config.json | Description |
|-------------------------------|--------------------------|-------------|
| **Admin** | `admin` | Can run any command |
| **Monitor** | `monitor` | Can only run commands that do not change the server's state |

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Change permission**\
   Switch to **Expert mode** and select the **Admin** option in the **RCON permission** field in the **Security and RCON** area.

4. **Restart the server**\
   Save the setting and restart your server.

### Restrict commands with blacklist and whitelist

In the `"rcon"` section you can also define which commands are allowed over RCON. Both entries are lists of commands and are empty after the installation. There is no field for them in the **Config Editor**, you edit the entries directly in `config.json`.

| Entry | Description |
|-------|-------------|
| `blacklist` | Commands in this list cannot be run over RCON |
| `whitelist` | If the list contains commands, only these can be run over RCON |

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open config.json**\
   Open the file `config.json` in the root directory of your server and find the `"rcon"` section.

4. **Adjust the lists**\
   Enter the desired commands in `"blacklist"` or `"whitelist"`. Leave the other entries in the `"rcon"` section unchanged.

   > [!TIP]
   > Check the file with a JSON formatter like [JSONLint](https://jsonlint.com/) after editing – a single missing or extra comma is enough to prevent the server from starting.

5. **Start the server**\
   Save the file and start your server.

### Number of simultaneous RCON connections

You define how many RCON clients may be connected at the same time in the **Config Editor** in **Expert mode**, in the **Security and RCON** area, with the **RCON connections** field. Allowed values are `1` to `16`, the default is `16`. The field writes the `maxClients` entry in the `"rcon"` section of `config.json`. Save the setting and restart your server.

## Connect with RCON

1. **Open RCON tool**\
   Open an RCON tool that supports the BattlEye RCon protocol.

2. **Enter connection details**\
   Enter the [RCON credentials](#rcon-credentials): address, RCON port and password.

3. **Run commands**\
   Once connected, you can run the commands from the following table.

## RCON commands

| Command | Description | `admin` | `monitor` |
|---------|-------------|---------|-----------|
| `#players` | Lists all players with their player ID | Yes | Yes |
| `#kick <playerId>` | Kicks a player, who can rejoin afterwards | Yes | No |
| `#ban create <playerId/identityId> <duration> [reason]` | Bans a player, the duration is given in seconds (`0` = permanent) | Yes | No |
| `#ban remove <identityId>` | Removes a ban | Yes | No |
| `#ban list [page]` | Shows the bans with BanID, Player UID and duration, 25 per page over RCON (10 in game) | Yes | No |
| `#restart` | Restarts the running scenario, players stay connected | Yes | No |
| `#shutdown` | Shuts down the server and disconnects all players | Yes | No |
| `@logout` | Logs out the RCON client and frees its slot immediately | Yes | Yes |

The player ID (`5` in the examples) is shown by `#players`. It only works while the player is connected to the server. If the player is no longer online, ban them by their identityId instead.

Examples:

```text
#ban create 5 3600 Teamkilling
#ban create 5 0
#ban list 2
```

> [!NOTE]
> The commands `#login`, `#logout`, `#roles` and `#id` are only meant for players in the game and do not work over RCON. To learn how to log in as admin in the game, see [Become Admin](/tutorials/gameserver/arma-reforger/become-admin). To kick and ban players directly in the game, see [Kick and Ban Players](/tutorials/gameserver/arma-reforger/kick-ban-players).

> [!TIP]
> Always end your RCON session with `@logout`. If you simply close your RCON tool, the server keeps the connection for a while until it is removed by a timeout. During that time it still occupies one of the **RCON connections** slots.
