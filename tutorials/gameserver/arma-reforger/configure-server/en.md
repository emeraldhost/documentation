---
slug: "configure-server"
language: "en"
title: "How to Configure Your Arma Reforger Server"
description: "Configure an Arma Reforger server via the Config Editor and the config.json"
tags: []
date: "2026-10-02"
visibility: "public"
cta: "gameserver"
product_keys: ["arma-reforger"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Configure Server"
sort: 10
related: ["gameserver/arma-reforger/use-rcon", "gameserver/arma-reforger/improve-performance", "gameserver/arma-reforger/change-scenario-settings", "gameserver/arma-reforger/enable-crossplay"]
---
You can find the settings of your Arma Reforger server in two places:

- in the dashboard of your server in the **Config Editor** – here you set almost everything, e.g. the server name, passwords, scenario, view distances, voice chat, AI, RCON and the admin list
- in the `config.json` file in the root directory of your server – here you set the few entries that have no field in the **Config Editor**, e.g. mods or the scenario settings in the `missionHeader`

## Settings in the Config Editor

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Adjust values**\
   Adjust the desired fields (see table below).

4. **Restart the server**\
   Save the setting and restart your server.

### Available fields

| Field | Area | Description |
|-------|------|-------------|
| **Server name** | General | Name of your server in the server browser (at most 100 characters) |
| **Server password** | General | Password players have to enter to join. Leave empty for a public server. At most 64 characters, must not consist of numbers, + and - only. |
| **Admin password** | General | Password you use to log in as an admin in-game – see [Become Admin](/tutorials/gameserver/arma-reforger/become-admin). The password must be at least 3 and at most 64 characters long, must not contain spaces and must not consist of numbers, + and - only. |
| **Maximum players** | General | Maximum number of players on your server (`1` to `128`) |
| **Scenario** | General | The scenario your server loads – see [Change Scenario](/tutorials/gameserver/arma-reforger/change-scenario). All ids of the scenarios included in the game are listed in the console after the start. |
| **Listed in the server list** | General | Switch: when on, your server is shown in the server browser, when off, it is hidden there and can only be reached via direct connection |
| **Crossplay** | General | Switch: when on, players on Xbox and PlayStation 5 can join too, when off, only PC players – see [Use Crossplay](/tutorials/gameserver/arma-reforger/enable-crossplay) |
| **Mods are required** (Expert mode) | General | Switch: when on, players must load all server mods to join. Single mods can set this differently in the mod list – see [Add Mods](/tutorials/gameserver/arma-reforger/add-mods). |
| **First person only** | Gameplay and view | Switch: when on, all players are restricted to the first-person view, when off, the third-person view is allowed |
| **Maximum view distance** | Gameplay and view | Maximum view distance on the server in meters (`500` to `10000`) – see [Improve Performance](/tutorials/gameserver/arma-reforger/improve-performance) |
| **Auto save every** | Gameplay and view | Interval between automatic saves in minutes (`0` to `60`, `0` turns them off). Only applies when the scenario supports saves. |
| **Network view distance** (Expert mode) | Gameplay and view | Range in meters within which the server sends players data about vehicles and characters (`500` to `5000`) |
| **Minimum grass distance** (Expert mode) | Gameplay and view | Minimum grass distance in meters that is forced on the players (`0` or `50` to `150`). With `0`, no distance is forced. |
| **Radio across factions** (Expert mode) | Gameplay and view | Voice chat – see [Set Up Voice Chat](#set-up-voice-chat) |
| **Radio UI off** (Expert mode) | Gameplay and view | Voice chat – see [Set Up Voice Chat](#set-up-voice-chat) |
| **Direct speech UI off** (Expert mode) | Gameplay and view | Voice chat – see [Set Up Voice Chat](#set-up-voice-chat) |
| **BattlEye** | Security and RCON | Switch: when on, the BattlEye anti-cheat is active, when off, BattlEye is disabled. Without BattlEye, your server does not appear in the server browser on PlayStation 5 – see [Use Crossplay](/tutorials/gameserver/arma-reforger/enable-crossplay). |
| **Fast validation** (Expert mode) | Security and RCON | Switch: quickly checks on join whether the game data of players matches the server |
| **RCON password** (Expert mode) | Security and RCON | Password for remote access via RCON. The password must be at least 3 and at most 64 characters long, must not contain spaces and must not consist of numbers, + and - only – see [Use RCON](/tutorials/gameserver/arma-reforger/use-rcon). |
| **RCON permission** (Expert mode) | Security and RCON | **Monitor** or **Admin** for RCON tools – see [Use RCON](/tutorials/gameserver/arma-reforger/use-rcon#set-rcon-permissions) |
| **RCON connections** (Expert mode) | Security and RCON | How many RCON tools may be connected at the same time (`1` to `16`) |
| **AI off** | Operation and performance | Switch: when on, AI is turned off completely – see [Disable or Limit AI](/tutorials/gameserver/arma-reforger/disable-ai) |
| **AI limit** | Operation and performance | Maximum number of simultaneous AI characters (`-1` to `10000`, `-1` = unlimited) |
| **Join queue** (Expert mode) | Operation and performance | How many players may wait when the server is full (`0` to `50`, `0` turns the queue off) |
| **Slot reservation** (Expert mode) | Operation and performance | How many seconds the slot of a kicked player stays reserved (`5` to `300`) |
| **Save player data every** (Expert mode) | Operation and performance | Interval in seconds at which the server saves the player data (`1` to `3600`) |
| **Synchronise lobby players** (Expert mode) | Operation and performance | Switch: syncs the lobby player list with the server browser so it shows the right player count |
| **Maximum server FPS** (Expert mode) | Operation and performance | Upper limit for the server FPS (default: `120`). Allowed values are `1` to `1000`. |
| **Log FPS every** (Expert mode) | Operation and performance | Interval in seconds at which the server writes performance values such as FPS, memory usage, player and AI count to the log. `0` turns the output off. See [Improve Performance](/tutorials/gameserver/arma-reforger/improve-performance#measure-performance) and [Read Server Log](/tutorials/gameserver/arma-reforger/read-server-log). |
| **Automatic updates** | Server | Switch: when on, automatic server updates are active, when off, they are not – see [Control Automatic Updates](/tutorials/gameserver/arma-reforger/control-automatic-updates) |
| **Additional start parameters** (Expert mode) | Server | More start parameters for the server. After the installation, it contains `-loadSessionSave`, so the server loads the last save on start. |
| **RCON port** (Expert mode) | Server | Port RCON tools use to reach the server. Display only. |
| **Query port** (Expert mode) | Server | Port server browsers and tools use to read info like the player count. Display only. |
| **Admins without password** | Players and permissions | Players who are admin without the admin password. You enter the IdentityId or the SteamID64, at most 20 entries – see [Add Admin](/tutorials/gameserver/arma-reforger/add-admin). |

You only see fields marked (Expert mode) once you switch to **Expert mode** in the **Config Editor**. You find the **Admins without password** list on the left under **Players and permissions**.

> [!NOTE]
> The RCON port and the query port are set by EmeraldHost for your server. In **Expert mode**, you see them in the **RCON port** and **Query port** fields, but you cannot change them.

> [!TIP]
> If you enter a lower value for **Maximum server FPS**, your server uses fewer resources. You can find more about this under [Improve Performance](/tutorials/gameserver/arma-reforger/improve-performance).

## What the dashboard overwrites in the config.json

On **every** server start, the dashboard writes addresses, ports and some values from the **Config Editor** into the `config.json`.

> [!WARNING]
> The following entries of the `config.json` are overwritten on every start. Changing them directly in the file has no effect:
>
> - `bindAddress`, `bindPort`, `publicAddress`, `publicPort`
> - `a2s` (`address` and `port`)
> - `rcon` → `address`, `port`, `password`
> - `game` → `name`, `password`, `passwordAdmin`, `scenarioId`, `maxPlayers`
>
> So you change the server name, server password, admin password, scenario, maximum players and RCON password in the dashboard in the **Config Editor**. Addresses and ports are set by EmeraldHost and cannot be changed.

The dashboard does not overwrite any other entry on start. This includes the entries these fields in the **Config Editor** write: they write their value straight into the `config.json` when you save, and that value is kept on every start.

| Field in the Config Editor | Entry in the config.json |
|----------------------------|--------------------------|
| **Listed in the server list** | `game` → `visible` |
| **Crossplay** | `game` → `crossPlatform` |
| **Mods are required** (Expert mode) | `game` → `modsRequiredByDefault` |
| **Admins without password** | `game` → `admins` |
| **First person only** | `game` → `gameProperties` → `disableThirdPerson` |
| **Maximum view distance** | `game` → `gameProperties` → `serverMaxViewDistance` |
| **Auto save every** | `game` → `gameProperties` → `persistence` → `autoSaveInterval` |
| **Network view distance** (Expert mode) | `game` → `gameProperties` → `networkViewDistance` |
| **Minimum grass distance** (Expert mode) | `game` → `gameProperties` → `serverMinGrassDistance` |
| **Radio across factions** (Expert mode) | `game` → `gameProperties` → `VONCanTransmitCrossFaction` |
| **Radio UI off** (Expert mode) | `game` → `gameProperties` → `VONDisableUI` |
| **Direct speech UI off** (Expert mode) | `game` → `gameProperties` → `VONDisableDirectSpeechUI` |
| **BattlEye** | `game` → `gameProperties` → `battlEye` |
| **Fast validation** (Expert mode) | `game` → `gameProperties` → `fastValidation` |
| **RCON permission** (Expert mode) | `rcon` → `permission` |
| **RCON connections** (Expert mode) | `rcon` → `maxClients` |
| **AI off** | `operating` → `disableAI` |
| **AI limit** | `operating` → `aiLimit` |
| **Join queue** (Expert mode) | `operating` → `joinQueue` → `maxSize` |
| **Slot reservation** (Expert mode) | `operating` → `slotReservationTimeout` |
| **Save player data every** (Expert mode) | `operating` → `playerSaveTime` |
| **Synchronise lobby players** (Expert mode) | `operating` → `lobbyPlayerSynchronise` |

> [!NOTE]
> Bohemia Interactive recommends always keeping `fastValidation` set to `true` on public servers and limiting the server FPS. After the installation, the **Fast validation** switch is on, keep it that way for public servers. **Maximum server FPS** sets a limit of 120 FPS by default, so do not leave the field empty.

## Structure of the config.json

After the installation, the `config.json` looks like this (shortened). The values in the sections the dashboard overwrites depend on your entries in the **Config Editor**:

```json
{
  "bindAddress": "...",
  "bindPort": 2001,
  "publicAddress": "...",
  "publicPort": 2001,
  "a2s": { "address": "...", "port": 17777 },
  "rcon": {
    "address": "...",
    "port": 19999,
    "password": "...",
    "permission": "monitor",
    "blacklist": [],
    "whitelist": []
  },
  "game": {
    "name": "...",
    "password": "",
    "passwordAdmin": "...",
    "scenarioId": "...",
    "maxPlayers": 32,
    "visible": true,
    "crossPlatform": true,
    "gameProperties": {
      "serverMaxViewDistance": 500,
      "serverMinGrassDistance": 50,
      "networkViewDistance": 1000,
      "disableThirdPerson": false,
      "fastValidation": true,
      "battlEye": true,
      "VONDisableUI": false,
      "VONDisableDirectSpeechUI": false,
      "VONCanTransmitCrossFaction": false
    },
    "mods": []
  },
  "operating": {
    "disableAI": false,
    "aiLimit": -1,
    "lobbyPlayerSynchronise": true,
    "joinQueue": { "maxSize": 12 },
    "disableNavmeshStreaming": [],
    "playerSaveTime": 120,
    "disableServerShutdown": true
  }
}
```

> [!NOTE]
> Ports, addresses and the other values shortened with `...` are set automatically by the dashboard. The numbers for ports and players are only example values here.

### Entries you can change via SFTP

All entries that are not listed in the warning in the section [What the dashboard overwrites in the config.json](#what-the-dashboard-overwrites-in-the-configjson) are kept on server start. If an entry has a field in the **Config Editor** (see the table there), it is best to set it there. These entries have no field, you adjust them yourself in the `config.json`:

| Entry | Description |
|-------|-------------|
| `game` → `mods` | Mods that players automatically download when joining – see [Add Mods](/tutorials/gameserver/arma-reforger/add-mods) |
| `game` → `gameProperties` → `missionHeader` | Overrides settings of the scenario – see [Change Scenario Settings](/tutorials/gameserver/arma-reforger/change-scenario-settings) |
| `game` → `gameProperties` → `persistence` → `saveRetention` | How many saves the server keeps – see [Change Scenario Settings](/tutorials/gameserver/arma-reforger/change-scenario-settings) |
| `rcon` → `blacklist`, `whitelist` | Allowed or blocked commands for RCON – see [Use RCON](/tutorials/gameserver/arma-reforger/use-rcon#set-rcon-permissions) |
| `operating` → `disableNavmeshStreaming` | Controls whether the AI navmeshes are loaded piece by piece or completely – see [Improve Performance](/tutorials/gameserver/arma-reforger/improve-performance#disable-navmesh-streaming-optional) |
| `operating` → `disableServerShutdown` | Prevents the server from shutting down when the connection to the backend is lost – see [Troubleshoot Common Problems](/tutorials/gameserver/arma-reforger/troubleshoot-server) |

### Entries in the operating section

After the installation, the `operating` section is a separate top-level section in the `config.json`, i.e. next to `game` and not inside it. If it is missing in your file, you can add it yourself in exactly that place.

| Entry | Field in the Config Editor | Description |
|-------|----------------------------|-------------|
| `joinQueue` → `maxSize` | **Join queue** (Expert mode) | Size of the join queue when the server is full (`0` to `50`, `0` = disabled). After the installation, it is set to `12`. |
| `playerSaveTime` | **Save player data every** (Expert mode) | Interval in seconds at which the server saves the player data. After the installation, it is set to `120`. |
| `slotReservationTimeout` | **Slot reservation** (Expert mode) | How long in seconds a slot stays reserved for a kicked player (`5` to `300`, default `60`). The reservation only applies to so-called replication kicks. |
| `disableAI`, `aiLimit` | **AI off**, **AI limit** | Disable the AI completely or limit it – see [Disable or Limit AI](/tutorials/gameserver/arma-reforger/disable-ai) |
| `lobbyPlayerSynchronise` | **Synchronise lobby players** (Expert mode) | Synchronization of the player count with the server browser. On after the installation. |
| `disableNavmeshStreaming` | no field | After the installation, it is set to `[]`, so the server loads the entire navmesh into memory – see [Improve Performance](/tutorials/gameserver/arma-reforger/improve-performance#disable-navmesh-streaming-optional) |
| `disableServerShutdown` | no field | Behavior when the connection to the backend is lost. After the installation, it is set to `true` – see [Troubleshoot Common Problems](/tutorials/gameserver/arma-reforger/troubleshoot-server) |

> [!TIP]
> **Example**\
> This is what an `operating` section looks like that you create yourself because it is missing in your file:
>
> ```json
> "operating": {
>   "disableServerShutdown": true
> }
> ```
>
> Mind the comma after the closing bracket `}` of `game` so that both sections are separated correctly.

## How to edit the config.json

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open config.json**\
   Open the `config.json` file in the root directory of your server.

4. **Adjust entries**\
   Change the desired values. Make sure you only change entries that are not overwritten by the dashboard.

   > [!WARNING]
   > Entry names are case-sensitive. `VONDisableUI` works, `vonDisableUI` does not. Write numbers and `true`/`false` without quotation marks.

5. **Check the file**\
   Check the content of the file for errors before you save it.

   > [!TIP]
   > To do this, copy the content into a JSON formatter like [JSONLint](https://jsonlint.com/) – a single missing or extra comma is enough to prevent the server from starting.

6. **Start the server**\
   Save the file and start your server.

> [!IMPORTANT]
> If the `config.json` contains errors, your server will not start. Ideally, create a [backup](/tutorials/gameserver/create-backup) before making larger changes so you can return to the previous state at any time.

## Set up voice chat

You set up voice chat (VON) in the **Config Editor** in **Expert mode** in the **Gameplay and view** area. The fields write the matching entries in the `gameProperties` section inside `game` in the `config.json`:

| Field in the Config Editor | Entry in the config.json | After the installation | Description |
|----------------------------|--------------------------|------------------------|-------------|
| **Radio UI off** | `VONDisableUI` | off (`false`) | When on, the display for radio and voice chat is hidden for all players. Voice chat itself keeps working. |
| **Direct speech UI off** | `VONDisableDirectSpeechUI` | off (`false`) | When on, only the display for direct speech is hidden for all players |
| **Radio across factions** | `VONCanTransmitCrossFaction` | off (`false`) | When on, players can transmit on radios of other factions, when off, they can only listen there |

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor** and switch to **Expert mode**.

3. **Set the switches**\
   Turn the desired switches on or off in the **Gameplay and view** area.

4. **Restart the server**\
   Save the setting and restart your server.
