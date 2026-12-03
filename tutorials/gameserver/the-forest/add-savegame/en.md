---
slug: "add-savegame"
language: "en"
title: "How to Add a Savegame to Your The Forest Server"
description: "Add a savegame to a The Forest server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["the-forest"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Savegame"
sort: 2
related: ["gameserver/the-forest/add-admin", "gameserver/the-forest/create-backup", "gameserver/the-forest/download-savegame", "gameserver/the-forest/join-server"]
---

The Forest has **no world name**, it uses five fixed **save slots** (`1` to `5`) instead. A savegame is always a complete folder named `Slot1` to `Slot5` – not a single file. You upload that folder with all of its contents to your server and then set which slot should be loaded.

> [!TIP]
> Create a [backup](/tutorials/gameserver/the-forest/create-backup) of your current server save before uploading, in case you want to switch back later.

## Find your local savegame

1. **Open the savegame folder**\
   Press `Windows key + R`, enter the following path and confirm with Enter:

   ```text
   %userprofile%\AppData\LocalLow\SKS\TheForest
   ```

2. **Choose the right subfolder**\
   Open the folder whose name is a long sequence of numbers – that is your SteamID64. Inside it, switch to the `Multiplayer` folder.

   > [!NOTE]
   > `Multiplayer` contains the worlds in which you were the host yourself, `SinglePlayer` your singleplayer worlds. For a dedicated server you use a savegame from `Multiplayer`.

3. **Select the slot folder**\
   Inside you find the folders `Slot1` to `Slot5`. Choose the folder of the savegame you want to transfer – you need the **complete folder** including its contents.

## Upload the save in the dashboard

1. **Pack the save**\
   Pack the slot folder, e.g. `Slot1`, with all of its files into a `.zip`.

2. **Open Worlds**\
   Open your server's dashboard and click **Worlds** in the left sidebar.

3. **Upload**\
   Click **Upload** at the top, choose your `.zip` and click **Upload**. If the slot is taken already or the name does not fit, choose **Replace** or enter a free slot number from `1` to `5` under **New name**.

4. **Activate the save**\
   In the menu (**…**) of the uploaded save, choose **Set as standard** or **Switch now**. The dashboard then enters the slot in the **Config Editor** in the **Save slot** field.

Afterwards, check in the **Config Editor** in the **Save and world** category that **On start** is set to **Continue the save**. You can find more about the **Worlds** page under [Manage Worlds](/tutorials/gameserver/manage-worlds).

## Upload the savegame via SFTP

1. **Stop the server**\
   Stop your server via the dashboard. While the server is running it writes to the save files itself.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open the directory**\
   Change to the following directory:

   ```text
   /TheForestDedicatedServer_Data/Multiplayer/
   ```

   > [!NOTE]
   > If the folder does not exist yet, start the server once so the folder structure is created. Stop it again afterwards before uploading the files.

4. **Upload the slot folder**\
   Upload the complete folder `Slot1` (or `Slot2` to `Slot5`) with all of its files into this directory. If a folder with the same name already exists there, delete it first or rename your uploaded folder to a free slot number.

5. **Choose the slot in the Config Editor**\
   Open the **dashboard**, switch to the **Config Editor** and, in the **Save and world** category, choose the slot you uploaded in the **Save slot** field, e.g. **Slot 1** for the folder `Slot1`.

6. **Set On start to Continue the save**\
   In the same category, set the **On start** field to **Continue the save**.

7. **Start the server**\
   Save all changes and start your server. On startup it now loads your uploaded savegame.

> [!IMPORTANT]
> **On start** has to be set to **Continue the save**. If it is set to **Begin a new game**, the server generates a fresh world on every start and your progress is not saved – your uploaded savegame would be lost.

> [!WARNING]
> Some values in `config.cfg` are rewritten on server start from the fields in the dashboard – among them `initType`, `serverName`, `serverPassword`, `serverPasswordAdmin`, `serverPlayers`, `difficulty`, `enableVAC`, the ports and `serverSteamAccount`. Only change those values in the **Config Editor**. The `slot` value is also easiest to set there in the **Save slot** field.

> [!CAUTION]
> **Do not forget the Steam server token**\
> Without a valid Steam Game Server Login Token (GSLT) your server runs anonymously – player data and savegames may then not be stored correctly. Create a token with **App ID 242760** at [steamcommunity.com/dev/managegameservers](https://steamcommunity.com/dev/managegameservers) and enter it in the dashboard in the **Config Editor** in the **Server and performance** category in the **Steam server token** field.

> [!NOTE]
> The server saves automatically. You set how often in the **Config Editor** in the **Save and world** category in the **Auto save every** field – in minutes, from `15` to `60`. In `config.cfg` the value is stored as `serverAutoSaveInterval`.
