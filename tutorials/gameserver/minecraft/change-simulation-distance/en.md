---
slug: "change-simulation-distance"
language: "en"
title: "How to Change the Simulation Distance on a Minecraft Java Edition Server"
description: "Change the simulation distance on a Minecraft Java Edition server in the Config Editor or in server.properties"
tags: []
date: "2025-05-19"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Simulation Distance"
sort: 29
related: ["gameserver/use-config-editor", "gameserver/minecraft/change-view-distance", "gameserver/minecraft/improve-performance", "gameserver/minecraft/change-difficulty"]
---

The simulation distance (`simulation-distance`) defines how far around the players the world keeps running. In the **Config Editor** the setting is called **Simulation distance**. You change it there in a few clicks or directly in the `server.properties` file.

## What is the simulation distance?

The `simulation-distance` determines **the radius around the player in which entities and game mechanics are actively ticked**. It is given in chunks. This includes:

- **Mobs and animals**, they are only moved within this area
- **Redstone circuits**
- **Mob spawning**
- **Plant growth** and ticks of fire, water, dripstone, etc.

Chunks outside the simulation distance are still loaded (as long as they are inside the [`view-distance`](/tutorials/gameserver/minecraft/change-view-distance)), but are "frozen".

## Effects on the server

- Values that are too low cause farms, redstone and mobs to stop being active even at a short distance from the player.
- Higher values mean more server load, especially with many players or large systems.
- Do not set the simulation distance higher than the [view distance](/tutorials/gameserver/minecraft/change-view-distance) (**View distance** in the Config Editor).

## Change the simulation distance in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Choose the World category**\
   On the left under **Settings**, click **World**. The **Simulation distance** setting is already shown when **Simple mode** is selected. Alternatively, search for "simulation distance" in the search field at the top.

3. **Change the value**\
   Type in the value you want or adjust it with the `-` and `+` buttons. The Config Editor shows you the range `3` to `32` chunks and the default value `10`.

   ![Config editor, search "Simulation distance", "World" card: the "Simulation distance" field with the value 8 is highlighted](images/01-simulationsweite.en.webp)

4. **Review and save**\
   In the **Unsaved changes** bar, click **Review and save**. If your server is stopped, the change is saved right away and applies on the next start.

5. **Choose how to save**\
   If your server is running, the **Save changes** dialog opens. Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**.

   !["Save changes" dialog with the options under "When saving" (1), "Restart" selected, "No restart" locked, and the "Stop, save and start" button (2)](images/02-aenderungen-speichern.en.webp)

> [!NOTE]
> The **No restart** option is disabled for this setting. The simulation distance is stored in `server.properties`, which your server overwrites when it stops. That is why the server is stopped before saving.

You find more about the modes, categories and save options in the guide [Use the Config Editor](/tutorials/gameserver/use-config-editor).

## Change the simulation distance in server.properties

1. **Stop the server**\
   Stop your server before you edit the file. Otherwise it may overwrite your change when it stops.

2. **Open server.properties**\
   Open the `server.properties` file in the [File Manager](/tutorials/gameserver/use-file-browser) or connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Find the entry**\
   Search for the following entry:

   ```properties
   simulation-distance=10
   ```

4. **Change the value**\
   Change the value as required (e.g. `8` or `12`).

   ![server.properties in the "Edit File" dialog with the line simulation-distance=8, the caret in that line, the "Save" button is highlighted](images/03-server-properties-simulation-distance.en.webp)

5. **Start the server**\
   Save the file and start your server again.

> [!TIP]
> If you notice lag or high server load after a change, set the simulation distance back to a lower value. You find more tips under [Improve performance](/tutorials/gameserver/minecraft/improve-performance).
