---
slug: "add-mods"
language: "en"
title: "How to Add Mods to Your GTA San Andreas Server"
description: "Add gamemodes, filterscripts and plugins to a GTA San Andreas server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["gta-samp"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Mods"
sort: 2
related: ["gameserver/gta-samp/add-admin", "gameserver/gta-samp/create-backup", "gameserver/gta-samp/join-server", "gameserver/gta-samp/kick-ban-players"]
---

A SA-MP server has no classic mod system. It is extended in three ways:

| Way | What it is | Target folder |
|-----|------------|---------------|
| **Gamemode** | The main script that defines what happens on the server (roleplay, racing, freeroam …) | `/gamemodes/` |
| **Filterscript** | A small additional script that runs alongside the gamemode | `/filterscripts/` |
| **Plugin** | A native extension of the server, e.g. for MySQL or the streamer | `/plugins/` |

> [!NOTE]
> Your server runs the SA-MP 0.3.7 server with the configuration file `server.cfg` in the main directory. The easiest way to enter the gamemode, filterscripts and plugins is the **Config Editor** in the dashboard, in the **Gamemodes and plugins** section. The **Config Editor** writes your entries into `server.cfg`.

> [!WARNING]
> Stop your server via the dashboard before uploading files or changing the configuration.

## Install a gamemode

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Upload the gamemode**\
   Upload the `.amx` file of your gamemode to the following directory:

   ```text
   /gamemodes/
   ```

   > [!NOTE]
   > The server always needs the compiled `.amx` file. The matching `.pwn` file is only the source code and is not started by the server.

4. **Enter the gamemode**\
   Open the **Config Editor** in the dashboard and enter the file name **without** the `.amx` extension in the **Gamemode** field, followed by the number of rounds, for example:

   ```text
   my-gamemode 1
   ```

   The number after it defines how many rounds the gamemode runs before the server switches to the next entry. After the installation, this field contains `grandlarc 1`. In `server.cfg`, the entry reads `gamemode0 my-gamemode 1`.

5. **Start the server**\
   Save the change and start your server.

> [!TIP]
> If you want several gamemodes to rotate, add `gamemode1`, `gamemode2` and so on to `server.cfg`. The **Gamemode** field in the **Config Editor** stands for the entry `gamemode0`.

## Install a filterscript

Filterscripts run in addition to the gamemode and can be combined freely.

1. **Upload the filterscript**\
   Upload the `.amx` file via [SFTP](/tutorials/gameserver/establish-sftp-connection) to the following directory:

   ```text
   /filterscripts/
   ```

2. **Enter the filterscript**\
   In the **Config Editor**, enter the file name without `.amx` in the **Filterscripts** list, one entry per filterscript, for example `Race_System`. After the installation, the list contains `base`, `gl_actions`, `gl_property` and `gl_realtime`. In `server.cfg`, all filterscripts are on one line, separated by spaces:

   ```text
   filterscripts base Race_System Anticheat
   ```

3. **Start the server**\
   Save the change and start your server.

## Install a plugin

> [!IMPORTANT]
> Your server runs on **Linux** and therefore requires plugins as `.so` files. Windows plugins in `.dll` format do **not** work. Many plugins are offered for both systems – make sure to download the Linux version.

1. **Upload the plugin**\
   Upload the `.so` file via [SFTP](/tutorials/gameserver/establish-sftp-connection) to the following directory:

   ```text
   /plugins/
   ```

2. **Store the include**\
   If the plugin comes with an include file (e.g. `streamer.inc` or `sscanf2.inc`), you need it to compile your gamemode with it. On the server you can store it in the `/include/` folder.

3. **Enter the plugin**\
   In the **Config Editor**, enter the file name **with** its extension in the **Plugins** list, one entry per plugin, for example `mysql.so`. In `server.cfg` this looks like:

   ```text
   plugins mysql.so streamer.so
   ```

4. **Start the server**\
   Save the change and start your server.

## Add custom models

Your own vehicles, objects or skins as `.dff` and `.txd` files (custom models) only exist from SA-MP 0.3.DL on. Your server runs SA-MP 0.3.7, which does not support custom models. Settings such as `useartwork` and `artpath` therefore have no effect.

## Where do scripts store their data?

Everything a gamemode stores permanently – accounts, houses, vehicles, statistics – is created by the script itself. The only folder Pawn scripts are allowed to write to is:

```text
/scriptfiles/
```

> [!NOTE]
> Scripts cannot access files outside of `scriptfiles`. Many larger gamemodes store their data in a MySQL or SQLite database instead. How to back that data up is described under [Create Backup](/tutorials/gameserver/gta-samp/create-backup).

> [!IMPORTANT]
> Single-player mods for GTA San Andreas (`.asi` plugins, CLEO scripts, replaced models) are **not** server mods. They do not belong on the server and even prevent the multiplayer client from starting on your players' PCs.
