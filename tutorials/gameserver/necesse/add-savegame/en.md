---
slug: "add-savegame"
language: "en"
title: "How to Add a Savegame to Your Necesse Server"
description: "Add a savegame to a Necesse server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["necesse"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Savegame"
sort: 3
related: ["gameserver/necesse/add-admin", "gameserver/necesse/add-mods", "gameserver/necesse/create-backup", "gameserver/necesse/download-savegame"]
---

A Necesse world is **a single `.zip` file** named after the world – for example `My_World.zip`. Your server always loads the world `Save1` on startup, that is the file `Save1.zip`. You cannot change this name in the dashboard. For your server to load your world, you therefore upload it under the name `Save1.zip`.

> [!TIP]
> Create a [backup](/tutorials/gameserver/necesse/create-backup) of your current server world before uploading, in case you want to switch back later.

## Find your local world

1. **Open the savegame folder**\
   Press `Windows key + R`, enter the following path and confirm with Enter:

   ```text
   %appdata%\Necesse\saves\worlds
   ```

2. **Select the world file**\
   Every world is stored as its own `.zip` file in this folder. Pick the file of the world you want to transfer.

   > [!NOTE]
   > Do **not** extract the file. Necesse expects the world as a packed archive.

## Upload the world

1. **Stop the server**\
   Stop your server via the dashboard. While the server is running it writes to the world file itself.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open the directory**\
   Change into the following directory:

   ```text
   /saves/worlds/
   ```

   > [!NOTE]
   > If the folder does not exist yet, start the server once so the folder structure is created. Stop it again before uploading the file. If the existing worlds of your server are located directly in `/saves/`, use that existing folder instead of `/saves/worlds/`.

4. **Back up the previous world**\
   Download the existing `Save1.zip` file to your PC or rename it, for example to `Save1_old.zip`. Otherwise it is overwritten in the next step.

5. **Upload the world file**\
   Rename your `.zip` file on your PC to `Save1.zip` and upload it into this directory.

6. **Start the server**\
   Start your server. Your uploaded world is now loaded on startup.

> [!CAUTION]
> **Mind upper and lower case**\
> Your server runs on Linux and is case sensitive. `Save1.zip` and `save1.zip` are two different files. If your file is not named exactly `Save1.zip`, the server creates a **new, empty world** named `Save1` instead.

> [!WARNING]
> The world name is passed as a startup parameter. A different entry in `/cfg/server.cfg` therefore has no effect.

> [!NOTE]
> **Adjust world settings**\
> The settings of a world (file `worldSettings.cfg`) are located **inside** the `.zip` file. To change them, download the file, extract it, edit `worldSettings.cfg` and pack the contents back into a `.zip` archive with the same name and the same structure.

> [!TIP]
> A renamed world file such as `Save1_old.zip` stays in the folder but is not loaded. If you want to switch back to it later, rename it back to `Save1.zip` while the server is stopped.
