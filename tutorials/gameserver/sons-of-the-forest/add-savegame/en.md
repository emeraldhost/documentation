---
slug: "add-savegame"
language: "en"
title: "How to Add a Savegame to Your Sons Of The Forest Server"
description: "Add a savegame to a Sons Of The Forest server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["sons-of-the-forest"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Savegame"
sort: 2
related: ["gameserver/sons-of-the-forest/add-admin", "gameserver/sons-of-the-forest/create-backup", "gameserver/sons-of-the-forest/download-savegame", "gameserver/sons-of-the-forest/join-server"]
---

You can transfer a local save to your server to continue playing with an existing world.

> [!WARNING]
> Sons Of The Forest does **not** store player data such as inventory, position and clothing in the world savegame. After the import your buildings and the world state are preserved, but all players start with a new character.

## Find the local savegame

1. **Open savegame folder**\
   Press `Windows Key + R`, enter the following path and confirm with Enter:

   ```text
   %userprofile%\AppData\LocalLow\Endnight\SonsOfTheForest\Saves
   ```

2. **Choose the right subfolder**\
   Open the folder named after your SteamID64 and inside it the folder `Multiplayer`. It contains all worlds in which you were the host yourself.

   > [!NOTE]
   > `MultiplayerClient` contains worlds in which you were only a guest, `Singleplayer` holds your single player worlds. For a dedicated server you need a save from `Multiplayer`.

3. **Identify the save**\
   Each save is a separate folder named with a random number (e.g. `1833122971`). It contains several files – among them various `.json` files and a `SaveData.zip` – that all belong together.

## Upload and apply the savegame

On your server every save lives in a numbered slot from `1` to `30`. A slot's folder is named after the slot number padded with leading zeros to ten digits, so slot `2` lives in the folder `0000000002`.

### Upload in the dashboard

1. **Pack the save**\
   Pack the folder of your save with all of its files into a `.zip`. If you rename the folder to a ten-digit slot number such as `0000000002` first, the dashboard takes over that slot.

2. **Open Worlds**\
   Open your server's dashboard and click **Worlds** in the left sidebar.

3. **Upload**\
   Click **Upload** at the top, choose your `.zip` and click **Upload**. If the folder name does not work as a slot, e.g. `1833122971`, the dialog asks you for another name. Enter a free slot number from `1` to `30`.

4. **Activate the save**\
   In the menu (**…**) of the uploaded save, choose **Set as standard** or **Switch now**. The dashboard then enters the slot number in the **Config Editor** in the **Save slot** field.

You can find more about the **Worlds** page under [Manage Worlds](/tutorials/gameserver/manage-worlds).

### Upload via SFTP

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Rename the folder**\
   Rename the save folder to a ten-digit number with leading zeros. This number will be your save slot and must be between `1` and `30`.

   > [!TIP]
   > **Example**
   >
   > ```text
   > 0000000002
   > ```

4. **Upload the save**\
   Upload the complete folder with all of its files into the following directory:

   ```text
   /serverconfig/Saves/DedicatedServer/Multiplayer/
   ```

5. **Set the save slot**\
   Open the **Config Editor** in the dashboard. In the **World and save** category, enter the folder number without leading zeros in the **Save slot** field (`0000000002` therefore means `2`) and set **Save on start** to **Continue**.

6. **Start the server**\
   Save the settings and start your server.

> [!IMPORTANT]
> **Save on start** must be set to **Continue**. If it is set to **Create new**, the slot is overwritten with a freshly generated world on the next server start and your uploaded save is lost.

> [!NOTE]
> The settings are stored in the file `/serverconfig/dedicatedserver.cfg` as `SaveSlot` and `SaveMode`. The Config Editor writes them there, so you do not need to edit the file yourself.

> [!WARNING]
> If the folder `/serverconfig/Saves/DedicatedServer/Multiplayer/` does not exist yet, start the server once so the folder structure is created automatically. Stop the server again afterwards before you upload the files.

> [!TIP]
> Create a [backup](/tutorials/gameserver/sons-of-the-forest/create-backup) of your current server savegame before uploading, in case you want to switch back later.
