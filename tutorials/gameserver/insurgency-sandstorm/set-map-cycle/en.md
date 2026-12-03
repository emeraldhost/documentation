---
slug: "set-map-cycle"
language: "en"
title: "How to Set Up a Map Cycle on Your Insurgency: Sandstorm Server"
description: "Set up a map cycle on an Insurgency: Sandstorm server"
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
short_title: "Set Map Cycle"
sort: 19
related: ["gameserver/insurgency-sandstorm/set-game-stats-token", "gameserver/insurgency-sandstorm/set-gsl-token", "gameserver/insurgency-sandstorm/set-server-password", "gameserver/insurgency-sandstorm/setup-coop-server"]
---

With a map cycle your server automatically rotates through a list of scenarios (map + game mode) that you define. The list is stored in a text file and loaded via a launch parameter.

## Step 1: Create the map cycle file

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Create the folder**\
   Go to the folder `Insurgency/Config/Server/`. If the `Config` and `Server` folders do not exist yet, create them.

4. **Create the file**\
   In this folder, create a text file, e.g. `MapCycle.txt`. The name is up to you – you can also create several lists (e.g. `Coop.txt`, `Versus.txt`).

5. **Enter the scenarios**\
   Enter the desired scenarios – **one scenario per line**:

   ```text
   Scenario_Refinery_Checkpoint_Security
   Scenario_Hideout_Push_Insurgents
   Scenario_Crossing_Firefight_West
   ```

   A full list of scenarios can be found in the [Change Scenario](/tutorials/gameserver/insurgency-sandstorm/change-scenario) guide or in the official [Server Admin Guide](https://mod.io/g/insurgencysandstorm/r/server-admin-guide).

## Step 2: Load the map cycle

1. **Open the Config Editor**\
   Open the **Config Editor** in the dashboard and switch to **Expert mode**.

2. **Adjust the parameter**\
   Enter the parameter `-MapCycle=` with the name of your file (**without** `.txt`) in the **Additional start parameters** field in the **Server and mods** group. The field is empty by default. If other parameters such as `-Mods` are already there, keep them and add `-MapCycle=` after them, separated by a space. Only **one** `-MapCycle=` may be active:

   ```text
   -MapCycle=MapCycle
   ```

3. **Start the server**\
   Save the setting and start your server.

> [!NOTE]
> The structure of a scenario name: `Scenario_<Map>_<GameMode>_<Team>`. The game mode `Checkpoint` is co-op, `Push`/`Firefight`/`Skirmish` are versus modes. For the `Skirmish` mode the team part is omitted.
