---
slug: "configure-server"
language: "en"
title: "How to Configure Your Counter-Strike 2 Server"
description: "Configure a Counter-Strike 2 server"
tags: []
date: "2026-04-03"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["counter-strike-2"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Configure Server"
sort: 5
related: ["gameserver/counter-strike-2/change-game-mode", "gameserver/counter-strike-2/change-map", "gameserver/counter-strike-2/create-backup", "gameserver/counter-strike-2/join-server"]
---

You find the settings of your Counter-Strike 2 server in two places:

- in the dashboard of your server in the **Config Editor** – here you set the server name, passwords, game mode, start map and the most important round, team and bot rules
- in the config files in the `/game/csgo/cfg/` directory – here you set everything else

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

| Section | Fields |
|---------|--------|
| **General** | **Server name**, **Server password**, **Maximum players** (1 to 64, bots included), **Game mode**, **Start map**, **Region**, **Server tags** |
| **Rounds and economy** | **Maximum rounds**, **Round time**, **Round time on bomb maps**, **Freeze time**, **Buy time**, **Start money**, **Maximum money**, **C4 timer**, **Warmup time**, **Switch sides at halftime**, **Overtime**, **Time limit per map**, **Buy anywhere** (Expert mode) |
| **Teams and bots** | **Friendly fire**, **Auto team balance**, **Kick idle players and team killers**, **All talk**, **Bots**, **Bot mode**, **Bot difficulty**, **Maximum team size difference** (Expert mode), **Teammate collision** (Expert mode), **Dead talk** (Expert mode) |
| **Server and SourceTV** | **Steam server token**, **Hibernate when empty**, **Automatic updates** and in Expert mode **Visible slots**, **Client file check**, **Allow cheats**, **SourceTV**, **SourceTV delay**, **Record demos**, **SourceTV port**, **RCON password** and **Additional start parameters** |

Fields marked (Expert mode) only show up once you switch to **Expert mode** in the **Config Editor**.

> [!NOTE]
> The **Config Editor** stores the round, team and bot rules in the rules file of the active game mode, e.g. `gamemode_competitive_server.cfg`. They therefore only apply to the game mode that is set when you save. In **Wingman** mode CS2 reads a different rules file, so these fields have no effect there.

> [!TIP]
> For your server to be listed publicly in the server browser, you need a **Steam server token** (app ID 730). You create it for free at Steam under “Manage game servers”.

## Edit server.cfg

The server runs `server.cfg` on every map start. You can edit it yourself for settings the **Config Editor** does not offer. After the installation it only contains a comment.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection) or use the **File Browser** in the dashboard.

3. **Open server.cfg**\
   Open the `server.cfg` file at:

   ```text
   /game/csgo/cfg/server.cfg
   ```

4. **Adjust settings**\
   Adjust the desired values (see table below).

5. **Start the server**\
   Save the file and start your server.

> [!WARNING]
> The dashboard sets `hostname`, `sv_password`, `rcon_password` and `sv_setsteamaccount` on start from the **Server name**, **Server password**, **RCON password** and **Steam server token** fields. Do not enter these values in `server.cfg`, change them in the **Config Editor** instead.

### Important settings

These settings in `server.cfg` apply to all game modes and are not reset by the game mode configs. You find most of them in the **Config Editor** as well:

| Setting | Description | Example |
|---------|-------------|---------|
| `sv_region` | Region in the server browser (**Region** field) | `3` |
| `sv_tags` | Tags for the server browser search (**Server tags** field) | `german,retake` |
| `sv_alltalk` | Everyone can hear each other, 0 = off, 1 = on (**All talk** field) | `0` |
| `sv_hibernate_when_empty` | Hibernate without players, 0 = off, 1 = on (**Hibernate when empty** field) | `1` |
| `sv_visiblemaxplayers` | Slots shown in the server browser, `-1` = same as **Maximum players** (**Visible slots** field) | `-1` |
| `tv_enable` | SourceTV, 0 = off, 1 = on (**SourceTV** field) | `0` |

> [!TIP]
> **Example**
>
> ```text
> sv_region 3
> sv_tags german,retake
> sv_alltalk 0
> ```

## Game mode configs

Each game mode has its own config file that is loaded when the mode is selected:

| File | Game mode |
|------|-----------|
| `gamemode_competitive.cfg` | Competitive |
| `gamemode_competitive2v2.cfg` | Wingman |
| `gamemode_casual.cfg` | Casual |
| `gamemode_deathmatch.cfg` | Deathmatch |
| `gamemode_custom.cfg` | Custom |
| `gamemode_armsrace.cfg` | Arms Race |
| `gamemode_demolition.cfg` | Demolition |

> [!NOTE]
> The game mode configs reset round rules such as `mp_maxrounds`, `mp_roundtime`, `mp_freezetime`, `mp_startmoney` or `mp_friendlyfire` as well as the bots to their defaults on every map start. That is why these settings have no effect in `server.cfg`. Right after the game mode config, CS2 runs the file `gamemode_<mode>_server.cfg`, e.g. `gamemode_competitive_server.cfg`. The **Config Editor** writes the fields of the **Rounds and economy** and **Teams and bots** sections into it. If you want to change further rules, add them to this file.

> [!TIP]
> **Example for `gamemode_competitive_server.cfg`**
>
> ```text
> mp_maxrounds 24
> mp_roundtime_defuse 1.92
> mp_freezetime 15
> mp_buytime 20
> mp_startmoney 800
> mp_maxmoney 16000
> mp_friendlyfire 1
> ```

## Useful console commands

You can execute the following commands via the **server console** in the dashboard:

| Command | Description |
|---------|-------------|
| `mp_warmup_end` | End warmup phase |
| `mp_restartgame 1` | Restart game immediately |
| `changelevel de_dust2` | Change map |
| `bot_kick` | Remove all bots |
| `bot_add_t` | Add bot to Terrorists |
| `bot_add_ct` | Add bot to Counter-Terrorists |
