---
slug: "add-mods"
language: "en"
title: "How to Add Mods to Your Counter-Strike Global Offensive Server"
description: "Add mods and plugins to a Counter-Strike Global Offensive server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["counter-strike-global-offensive"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Mods"
sort: 2
related: ["gameserver/counter-strike-global-offensive/add-admin", "gameserver/counter-strike-global-offensive/create-backup", "gameserver/counter-strike-global-offensive/join-server", "gameserver/counter-strike-global-offensive/kick-ban-players"]
---

Plugins on a Counter-Strike Global Offensive server run through **Metamod:Source** and **SourceMod**. You need **both**: Metamod:Source hooks into the Source Engine, and SourceMod builds on top of it to provide the plugin environment and the admin features.

> [!IMPORTANT]
> Your server runs on Linux. Always download the **Linux package** (`.tar.gz`) of Metamod:Source and SourceMod – the `.zip` package is the Windows build and will not work.

> [!IMPORTANT]
> Use the **1.12** branch for both. Metamod:Source version **2.0** is built for Source 2 and therefore only for Counter-Strike 2 – it does not work on a Counter-Strike Global Offensive server.

> [!NOTE]
> **Already pre-installed**\
> Metamod:Source and SourceMod of the 1.12 branch are already included with the installation of your server, and a reinstall sets them up again. You only need the next two sections if you want to install a newer version or restore a removed installation. For plugins, you can continue directly with [Install plugins](#install-plugins).

> [!NOTE]
> Your players do not have to install anything. Plugins are executed server-side only, no downloads are required on the player's side.

## Install Metamod:Source

1. **Download Metamod:Source**\
   Download the current stable version of [Metamod:Source](https://www.metamodsource.net/downloads.php?branch=stable) (1.12 branch) as a **Linux** package (`.tar.gz`).

2. **Stop the server**\
   Stop your server via the dashboard.

3. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

4. **Upload the files**\
   Extract the archive and upload the `addons` folder it contains to the following directory:

   ```text
   /csgo/
   ```

   Afterwards the folder `/csgo/addons/metamod/` exists.

5. **Start the server**\
   Start your server and check in the server console with `meta version` whether Metamod:Source was loaded.

> [!NOTE]
> You do not have to create your own `metamod.vdf` – since Metamod:Source 1.10.0 the matching file is already part of the package. An entry in a `gameinfo.gi` is not needed either, that only applies to Counter-Strike 2.

## Install SourceMod

1. **Download SourceMod**\
   Download the current stable version of [SourceMod](https://www.sourcemod.net/downloads.php) (1.12 branch) as a **Linux** package (`.tar.gz`).

2. **Stop the server**\
   Stop your server via the dashboard.

3. **Upload the files**\
   Extract the archive and upload the `addons` and `cfg` folders it contains via [SFTP](/tutorials/gameserver/establish-sftp-connection) to the following directory:

   ```text
   /csgo/
   ```

   Existing folders are merged, not replaced. Afterwards the folder `/csgo/addons/sourcemod/` exists.

4. **Start the server**\
   Start your server and check in the server console with `sm version` whether SourceMod was loaded.

## Install plugins

1. **Download the plugin**\
   Download the plugin you want. Ready-to-use plugins come as a `.smx` file.

2. **Stop the server**\
   Stop your server via the dashboard.

3. **Upload the plugin**\
   Upload the `.smx` file via [SFTP](/tutorials/gameserver/establish-sftp-connection) to the following directory:

   ```text
   /csgo/addons/sourcemod/plugins/
   ```

4. **Start the server**\
   Start your server and check with `sm plugins list` whether the plugin was loaded.

> [!WARNING]
> Not every SourceMod plugin supports Counter-Strike Global Offensive. Before uploading, check whether the plugin is explicitly offered for CS:GO.

## Add custom maps

> [!TIP]
> Without SFTP, open **Worlds** in the dashboard: there you upload a map as a `.bsp` or `.zip` file and activate it. Your server then starts on that map, which matches the **Start map** field in the **Config Editor**.

1. **Download the map**\
   Download the map you want. Maps come as a `.bsp` file, sometimes together with additional files such as sounds or models.

2. **Stop the server**\
   Stop your server via the dashboard.

3. **Upload the map**\
   Upload the `.bsp` file via [SFTP](/tutorials/gameserver/establish-sftp-connection) to the following directory:

   ```text
   /csgo/maps/
   ```

4. **Start the server**\
   Start your server. Use `changelevel <map name>` in the server console to switch to the new map.

> [!WARNING]
> Custom maps only exist on the server. Your players need the map as well. If the **Downloads from the server** switch is on in the **Config Editor** in **Expert mode** (default), they download the map directly from the server when connecting, but that takes a while. FastDL is faster.

## Set up FastDL

With FastDL your players automatically download custom maps and additional files from a web space when connecting, instead of having to install them manually.

1. **Put the files on your web space**\
   Create a folder on your web space and mirror the folder structure of the server inside it, for example `maps/`, `sound/` and `models/`. Copy the required files into the matching folders.

2. **Compress the files**\
   Compress the files on the web space in the `.bz2` format. `de_example.bsp` becomes `de_example.bsp.bz2`.

3. **Add the download address**\
   In the dashboard, open the **Config Editor**, turn on **Expert mode** and enter the address of your FastDL folder in the **FastDL URL** field in the **Security** section, for example:

   ```text
   https://emerald.game/fastdl/
   ```

   The Config Editor writes it as `sv_downloadurl` to `/csgo/cfg/server.cfg`.

4. **Start the server**\
   Click **Review and save** and choose **Restart**.

> [!NOTE]
> The files have to exist on the server **and** on the web space. The server loads the map itself from `/csgo/maps/`, your players fetch it through the FastDL address.

## Folder structure at a glance

```text
/csgo/addons/metamod/
/csgo/addons/sourcemod/
/csgo/addons/sourcemod/plugins/     <- .smx plugin files
/csgo/addons/sourcemod/configs/     <- configurations, e.g. admin lists
/csgo/maps/                         <- maps
/csgo/cfg/                          <- server.cfg and other configurations
```

## Verify the installation

Enter the following commands in the server console:

| Command | Description |
|--------|-------------|
| `meta version` | Show the Metamod:Source version |
| `meta list` | Show the extensions loaded by Metamod |
| `sm version` | Show the SourceMod version |
| `sm plugins list` | Show the loaded SourceMod plugins |

> [!WARNING]
> If the server answers one of these commands with `Unknown command`, that component was not loaded. In that case check whether you used the Linux package of the 1.12 branch and whether the folders really are located under `/csgo/addons/`.

> [!WARNING]
> Always stop your server before uploading files.

> [!TIP]
> To learn how to give yourself admin rights with SourceMod afterwards, see [Add Admin](/tutorials/gameserver/counter-strike-global-offensive/add-admin).
