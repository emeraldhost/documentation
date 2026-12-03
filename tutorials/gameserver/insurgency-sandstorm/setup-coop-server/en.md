---
slug: "setup-coop-server"
language: "en"
title: "How to Set Up a Co-Op Server on Your Insurgency: Sandstorm Server"
description: "Set up a co-op server on an Insurgency: Sandstorm server"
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
short_title: "Set Up Co-Op Server"
sort: 21
related: ["gameserver/insurgency-sandstorm/set-map-cycle", "gameserver/insurgency-sandstorm/set-server-password", "gameserver/insurgency-sandstorm/team-kill-settings", "gameserver/insurgency-sandstorm/use-rcon"]
---

In co-op mode (e.g. **Checkpoint**) you play together with other players against AI enemies. To do this you set a co-op scenario and adjust the bot settings in the **Config Editor**. You enter further mode settings in `Game.ini`.

## Step 1: Set the co-op scenario

1. **Open dashboard**\
   Open the dashboard of your server and navigate to the **Config Editor**.

2. **Set scenario and map**\
   In the **General** group, enter a checkpoint scenario in the **Scenario** field, e.g.:

   ```text
   Scenario_Refinery_Checkpoint_Security
   ```

   Set the matching map in the **Start map** field (here `Refinery`). A full list can be found in [Change Scenario](/tutorials/gameserver/insurgency-sandstorm/change-scenario).

## Step 2: Adjust the co-op settings

1. **Adjust the bot settings**\
   In the **Config Editor**, adjust the fields you want in the **Coop and bots** group and save the settings:

   | Field | Default | Description |
   |-------|---------|-------------|
   | **AI difficulty** | `0.5` | How well AI enemies aim and react, from `0` (easy) to `1` (hard) |
   | **Friendly bots** | `4` | How many AI teammates fight on your side when slots are free |
   | **Minimum enemies** | `6` | How many AI enemies are at least active at the same time |
   | **Maximum enemies** | `12` | How many AI enemies are at most active at the same time |
   | **Vehicle insertion** (Expert mode) | on | Players start with a vehicle ride into the area on maps that support it |

2. **Stop the server**\
   There is no field for the following values. Stop your server via the dashboard.

3. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

4. **Open Game.ini**\
   The `Game.ini` file is located in the `Insurgency/Saved/Config/LinuxServer/` directory. Open it.

5. **Scale the enemy count (optional)**\
   Add the following value to the `[/Script/Insurgency.INSCoopMode]` section. If the section is missing, add it:

   ```ini
   [/Script/Insurgency.INSCoopMode]
   MaxPlayersToScaleEnemyCount=8
   ```

   | Setting | Default | Description |
   |---------|---------|-------------|
   | `MaxPlayersToScaleEnemyCount` | `8` | Scales the enemy count to the player/bot count |

6. **Adjust checkpoint settings (optional)**\
   For the Checkpoint mode you can additionally use the following section:

   ```ini
   [/Script/Insurgency.INSCheckpointGameMode]
   DefendTimer=90
   DefendTimerFinal=180
   RetreatTimer=10
   RespawnDPR=0.1
   RespawnDelay=20
   PostCaptureRushTimer=30
   bForceSoloWaves=True
   ```

   | Setting | Default | Description |
   |---------|---------|-------------|
   | `DefendTimer` | `90` | Time to defend against the counterattack |
   | `DefendTimerFinal` | `180` | Extension of the counterattack on the final point |
   | `RetreatTimer` | `10` | Time before bots retreat after a counterattack |
   | `RespawnDPR` | `0.1` | "Dead player ratio" before the bot team respawns |
   | `RespawnDelay` | `20` | Bot respawn delay |
   | `PostCaptureRushTimer` | `30` | Time bots rush the cache after destruction |
   | `bForceSoloWaves` | `True` | Enables the reinforcement waves system from local play |

7. **Start the server**\
   Save the file and start your server.

> [!TIP]
> You can find more bot settings in [Add Bots](/tutorials/gameserver/insurgency-sandstorm/add-bots).
