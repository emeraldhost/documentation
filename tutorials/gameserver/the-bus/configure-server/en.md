---
slug: "configure-server"
language: "en"
title: "How to Configure Your The Bus Server"
description: "Configure a The Bus server using the dashboard, the admin menu and the ServerSettings.cfg"
tags: []
date: "2026-02-24"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["the-bus"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Configure Server"
sort: 10
related: ["gameserver/the-bus/change-traffic", "gameserver/the-bus/change-weather", "gameserver/the-bus/create-backup", "gameserver/the-bus/download-savegame"]
---

You can configure your The Bus server via the **dashboard**, the **in-game admin menu** and the `ServerSettings.cfg` file.

## Settings in the Config Editor

In the dashboard you can adjust the following options:

| Setting | Description |
|---------|-------------|
| **Server name** | The name your server shows in the in-game server list (64 characters at most) |
| **Server password** | Password that players need to enter to join. Leave it empty for an open server. |
| **Admin password** | Password for the admin menu. The default is `BitteAendereMich`, and the field cannot be empty. |
| **Maximum players** | The maximum number of players on the server (`1` to `64`, default `20`) |
| **Listed in the server list** | Switch: when on, your server is shown in the public server list, when off it is hidden there |
| **Automatic updates** | Switch: when on, your server fetches the latest game version on every start, when off it keeps the installed version |
| **Steam beta branch** (expert mode) | Name of a Steam beta branch, leave it empty for the regular version. Reinstall the server after a change. |

You only see the **Steam beta branch** field after switching to **Expert mode** in the **Config Editor**.

1. **Open the dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Change the value**\
   Adjust the desired field.

4. **Save and restart**\
   Save the setting and restart your server.

> [!NOTE]
> On every start, the dashboard writes these values into the file `/TheBus/Settings/ServerSettings.cfg` (keys `serverName`, `serverPassword`, `adminPassword`, `listServerAsPublic` and `maxPlayerCount`). Changes to these values that you make in-game or directly in the file are reset on the next restart. So always change these settings in the **Config Editor** in the dashboard.

> [!WARNING]
> Change the default admin password `BitteAendereMich` right away. Anyone who knows the admin password gets access to the admin menu and therefore to the server settings.

## In-Game Admin Menu

You open the **admin menu** via the pause menu (protected by the admin password). It lets you configure, among other things, the map, operating plan and fleet:

| Setting | Description |
|---------|-------------|
| **Map** | Select the active map |
| **Operating plan** | Set the operating plan for bus routes |
| **Fleet** | Set the available buses (fleet) |

> [!NOTE]
> Changes to the map, fleet and operating plan made in the admin menu are saved to the server settings and are kept after a restart.

You can find out how to change the map, operating plan and fleet in detail in the guides [Change Map](/tutorials/gameserver/the-bus/change-map), [Change Operating Plan](/tutorials/gameserver/the-bus/change-operating-plan) and [Change Fleet](/tutorials/gameserver/the-bus/change-fleet). To use a map from a DLC, see [Add DLC Map](/tutorials/gameserver/the-bus/add-dlc-map).

## Other Settings in the ServerSettings.cfg

The dashboard does not overwrite any other entries in `/TheBus/Settings/ServerSettings.cfg`. You find them in the **Config Editor** in **Expert mode** under **More settings**, or you change them directly in the file:

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Edit the file**\
   Open the file `/TheBus/Settings/ServerSettings.cfg` (JSON format) and change the desired value.

   > [!TIP]
   > Check the file after editing with a JSON formatter such as [JSONLint](https://jsonlint.com/) – a single missing or extra comma is enough for the server to no longer be able to read the settings.

4. **Start the server**\
   Save the file and start your server again.

## Available Commands

You enter the following commands in the in-game chat with a leading slash, e.g. `/list`. You need Owner or Admin permissions for this, see [Add Admin](/tutorials/gameserver/the-bus/add-admin).

> [!NOTE]
> Enter commands only in the in-game chat. On our servers, the console in the dashboard only shows the server output and does not accept commands. Use `/commands` to show all commands in-game.

| Command | Description |
|---------|-------------|
| `/list` | Show players |
| `/kick` | Kick a player |
| `/exit` | Close the server |
| `/stop` | Close the server |
| `/ban` | Ban a player |
| `/unban` | Unban a player |
| `/tempban` | Ban a player for some time |
| `/send` | Send a message to the chat |
| `/say` | Send a message to the chat |
| `/clearBusses` | Delete uncontrolled buses on the map |
| `/mod` | Turn a player into a moderator |
| `/admin` | Turn a player into an admin |
| `/user` | Turn a player into a regular player (User) |
| `/whisper` | Send a private message to another player |
| `/operatingPlan` | Set the operating plan |
| `/fleet` | Set the fleet |
| `/map` | Set the current map |
| `/reload` | Reload the server |
| `/date` | Set the current date |
| `/time` | Set the current time |
| `/useRealTime` | Enable the real time (UseRealTime) |
| `/weather` | Set the weather |
| `/mapList` | Show available maps |
| `/tp` | Teleport a player to the coordinates x y z |
| `/tpd` | Teleport a player directionally by x y z |
| `/commands` | Show all commands |
| `/mute` | Mute a player for the entire server |
| `/unmute` | Unmute a player for the entire server |
| `/spawnBus` | Spawn a bus at a stop |
| `/dlc` | Activate or deactivate a DLC |
| `/tickets` | Change the ticket chance (`0` to `100`) |
| `/traffic` | Change the traffic density |
| `/aiBus` | Enable or disable AI buses |
| `/version` | Print the version |
| `/tickrate` | Log the tickrate every 10 seconds |

You assign the Owner rank with `/owner <playername>`. This command comes from the official [server guide by TML-Studios](https://steamcommunity.com/sharedfiles/filedetails/?id=3464410642) and does not appear in the output of `/commands`. For more details, see [Add Admin](/tutorials/gameserver/the-bus/add-admin).

> [!WARNING]
> Always stop or start your server via the dashboard and not with `/exit` or `/stop` in-game.

If your server does not run as expected, the guide [Troubleshoot Server](/tutorials/gameserver/the-bus/troubleshoot-server) will help you.
