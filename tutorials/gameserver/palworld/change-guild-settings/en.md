---
slug: "change-guild-settings"
language: "en"
title: "How to Change Guild Settings on Your Palworld Server"
description: "Change guild settings on a Palworld server"
tags: []
date: "2026-02-28"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["palworld"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Guild Settings"
sort: 8
related: ["gameserver/palworld/change-egg-hatching-time", "gameserver/palworld/change-equipment-durability", "gameserver/palworld/change-hp-regeneration", "gameserver/palworld/change-max-dropped-items"]
---

You can adjust the maximum number of guild members, bases and workers.

## Change the guild settings in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the settings**\
   You find **Members per guild** on the left under **Settings** in the **Players and guilds** category, **Bases per guild** and **Workers per base** in the **World and bases** category. Alternatively, search for the name of the setting in the search field at the top.

3. **Change the values**\
   Enter the values you want:

   | Setting | Allowed | Default |
   |---------|---------|---------|
   | **Members per guild** | `1` to `100` | `20` |
   | **Bases per guild** | `1` to `10` | `4` |
   | **Workers per base** | `1` to `50` | `15` |

   The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `PalWorldSettings.ini` when it stops.

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Change the guild settings via SFTP

> [!WARNING]
> Make sure your server is stopped before editing the config file. Changes to the `PalWorldSettings.ini` will otherwise be overwritten by the game.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open config file**\
   Open the file `PalWorldSettings.ini` at:

   ```text
   /Pal/Saved/Config/LinuxServer/PalWorldSettings.ini
   ```

4. **Adjust guild settings**\
   All settings are in a single `OptionSettings=(...)` line. Find the following entries in it and change only the values:

   ```text
   GuildPlayerMaxNum=20
   BaseCampMaxNumInGuild=4
   BaseCampWorkerMaxNum=15
   ```

5. **Start the server**\
   Save the file and start your server.

## All parameters

| Setting in the Config Editor | Entry in the file | Default | Description |
|------------------------------|-------------------|---------|-------------|
| **Members per guild** | `GuildPlayerMaxNum` | `20` | Maximum players per guild |
| **Bases per guild** | `BaseCampMaxNumInGuild` | `4` | Maximum bases per guild |
| **Workers per base** | `BaseCampWorkerMaxNum` | `15` | Maximum workers per base |
| **Disband inactive guilds** | `bAutoResetGuildNoOnlinePlayers` | off | Disbands guilds whose members have not been online for a long time |
| **Disband guilds after** | `AutoResetGuildTimeNoOnlinePlayers` | `72` | Hours without a member online until a guild is disbanded (`1` to `720`). Only applies when **Disband inactive guilds** is on. |

> [!WARNING]
> High values for **Workers per base** (`BaseCampWorkerMaxNum`) can affect server performance.
