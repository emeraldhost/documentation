---
slug: "add-bots"
language: "en"
title: "How to Add Bots to Your Insurgency: Sandstorm Server"
description: "Add bots to an Insurgency: Sandstorm server"
tags: []
date: "2026-06-23"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["insurgency-sandstorm"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Bots"
sort: 2
related: ["gameserver/insurgency-sandstorm/add-admins", "gameserver/insurgency-sandstorm/add-mods", "gameserver/insurgency-sandstorm/add-mutators", "gameserver/insurgency-sandstorm/additional-parameters"]
---

Bots (AI enemies and teammates) are useful for filling co-op modes such as Checkpoint or adjusting the difficulty. You set the most important bot settings in the **Config Editor**, which writes them into the `Game.ini` file.

## Set up bots in the Config Editor

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor** and open the **Coop and bots** group.

3. **Adjust the values**\
   Adjust the fields you want:

   | Field | Default | Description |
   |-------|---------|-------------|
   | **AI difficulty** | `0.5` | How well AI enemies aim and react in co-op, from `0` (easy) to `1` (hard) |
   | **Friendly bots** | `4` | How many AI teammates fight on your side in co-op when slots are free |
   | **Minimum enemies** | `6` | How many AI enemies are at least active at the same time in co-op |
   | **Maximum enemies** | `12` | How many AI enemies are at most active at the same time in co-op. More enemies need more performance. |
   | **Bots in versus** | off | Also fills free slots with bots in versus modes |
   | **Vehicle insertion** (Expert mode) | on | In co-op, players start with a vehicle ride into the area on maps that support it |

4. **Save**\
   Save the settings. The **Config Editor** stops your server first, because the server rewrites `Game.ini` itself on shutdown.

## Bot count in versus (Game.ini)

There is no field for the number of bots per team in versus modes. You enter this value directly in `Game.ini`.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open Game.ini**\
   The `Game.ini` file is located in the `Insurgency/Saved/Config/LinuxServer/` directory. Open it.

4. **Enter the bot count**\
   Add the `BotQuota` value to the `[/Script/Insurgency.INSMultiplayerMode]` section. If the section is missing, add it:

   ```ini
   [/Script/Insurgency.INSMultiplayerMode]
   BotQuota=5
   ```

   `BotQuota` fills each team with bots up to this value. It only has an effect if the **Bots in versus** switch is turned on in the **Config Editor**.

5. **Start the server**\
   Save the file and start your server.

> [!WARNING]
> Only edit `Game.ini` while the server is stopped. Changes to a running instance are overwritten on shutdown.
