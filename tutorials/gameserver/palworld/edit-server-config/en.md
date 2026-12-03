---
slug: "edit-server-config"
language: "en"
title: "How to Edit Your Palworld Server Config"
description: "Edit a Palworld server config"
tags: []
date: "2026-01-06"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["palworld"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Edit Server Config"
sort: 22
related: ["gameserver/palworld/disable-death-penalty", "gameserver/palworld/download-savegame", "gameserver/palworld/enable-fast-travel", "gameserver/palworld/enable-hardcore-mode"]
---

The settings of your Palworld server are stored in the file `PalWorldSettings.ini`. You change most of them most easily in the **Config Editor** of the dashboard, without editing the file yourself.

## Change settings in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the setting**\
   On the left under **Settings**, the settings are sorted into the categories **General**, **Game rates**, **Gameplay**, **Players and guilds**, **World and bases**, **Network and performance** and **Server**. Alternatively, search for the name in the search field at the top, e.g. "Experience", or in **Expert mode** for the key from the file, e.g. `ExpRate`.

3. **Change the value**\
   Change the settings you want. Some settings are only shown in **Expert mode**. The **Unsaved changes** bar appears at the bottom.

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. For changes to `PalWorldSettings.ini`, **No restart** is not possible, because the server overwrites the file when it stops.

You can find more about modes, search and saving in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

> [!IMPORTANT]
> Leave the **Difficulty** setting (Expert mode, **General** category) at **None**. With any other level, the server ignores all custom rates and settings.

## What the dashboard overwrites on every start

On **every** server start, the dashboard rewrites some entries of `PalWorldSettings.ini`. If you change them directly in the file, it has no effect:

| Entry in the file | How to change it |
|-------------------|------------------|
| `ServerName`, `ServerDescription` | **Server name** and **Server description** in the **Config Editor** |
| `ServerPassword`, `AdminPassword` | **Server password** and **Admin password** in the **Config Editor** |
| `ServerPlayerMaxNum` | **Maximum players** in the **Config Editor** (at most 32) |
| `bEnableInvaderEnemy` | **Base raids** in the **Config Editor** |
| `bEnableNonLoginPenalty` | **Penalty for being offline** in the **Config Editor** |
| `DropItemAliveMaxHours` | **Dropped items despawn after** in the **Config Editor** |
| `PublicIP`, `PublicPort`, `RCONEnabled`, `RCONPort`, `RESTAPIEnabled`, `RESTAPIPort` | Set by EmeraldHost, cannot be changed |

## Edit the config file via SFTP

You can also change all other entries yourself in the file.

> [!WARNING]
> Stop your server before editing the config file, otherwise your changes will be overwritten by the game.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open config file**\
   Navigate to the following path and open the file `PalWorldSettings.ini`:

   ```text
   /Pal/Saved/Config/LinuxServer/PalWorldSettings.ini
   ```

4. **Adjust settings**\
   All settings are in a single `OptionSettings=(...)` line, separated by commas. Change only the values after the `=` and leave brackets, commas and quotation marks as they are. Then save the file.

5. **Start the server**\
   Restart your server for the changes to take effect.
