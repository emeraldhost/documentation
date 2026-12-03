---
slug: "add-savegame"
language: "en"
title: "How to Add a Savegame to Your StarRupture Server"
description: "Add a savegame to a StarRupture server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["starrupture"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Savegame"
sort: 1
related: ["gameserver/starrupture/create-backup", "gameserver/starrupture/download-savegame", "gameserver/starrupture/join-server"]
---

A StarRupture save consists of a **folder** named exactly like the session of your server, containing **two files with the same base name**: `AutoSave0.sav` and `AutoSave0.met`. In addition you have to enter the name of this folder in the **Config Editor** of the dashboard so the server finds and loads the save.

> [!TIP]
> Create a [backup](/tutorials/gameserver/starrupture/create-backup) of your current server save before uploading, in case you want to switch back later.

## Structure of the savegame

| Path | Content |
|------|---------|
| `/StarRupture/Saved/SaveGames/<SessionName>/AutoSave0.sav` | The actual save containing world, base and progress |
| `/StarRupture/Saved/SaveGames/<SessionName>/AutoSave0.met` | The matching metadata file – belongs to the `.sav` and is mandatory |
| `/StarRupture/Saved/SaveGames/SaveData.dat` | Higher level file that the server manages itself |

> [!NOTE]
> `.sav` and `.met` always belong together and have to share the same base name. If one of the two files is missing or the names differ, the server will not load the save.

## The DSSettings.txt file

Which session the server uses and whether it loads an existing save or creates a new world is set in the **Save** section of the **Config Editor** in the dashboard. The values are stored in the file `DSSettings.txt` in the main directory of your server:

```text
/DSSettings.txt
```

After the installation the file looks like this:

```text
{
    "SessionName": "MySaveGame",
    "SaveGameInterval": "300",
    "StartNewGame": "false",
    "LoadSavedGame": "true",
    "SaveGameName": "AutoSave0.sav"
}
```

| Field in the Config Editor | Value in DSSettings.txt | Meaning |
|----------------------------|-------------------------|---------|
| **Save folder** | `SessionName` | Name of the session – matches the folder name under `Saved/SaveGames/` exactly. Letters, digits, `_` and `-` only, `MySaveGame` by default |
| **Load save** | `LoadSavedGame` | When on, the server loads the chosen save on start (default) |
| **Save file** | `SaveGameName` | File name of the save, `AutoSave0.sav` by default. Must end in `.sav` and only applies when **Load save** is on |
| **Create a new world on start** | `StartNewGame` | When on, the server creates a completely new world on the next start |
| **Auto save every** | `SaveGameInterval` | Interval of the automatic save in seconds (`60` to `3600`, `300` by default) |

> [!WARNING]
> Change these values in the **Config Editor** and not directly in the file. The dashboard rewrites `SessionName` and `SaveGameInterval` from the **Config Editor** into the `DSSettings.txt` on every server start – a change in the file gets lost.

## Find your local savegame

You can find your own save from your PC under:

```text
C:\Program Files (x86)\Steam\userdata\<SteamID64>\1631270\remote\Saved\SaveGames\
```

> [!NOTE]
> `1631270` is the Steam app ID of StarRupture. The `<SteamID64>` folder consists of a long sequence of digits – how to determine your ID is described under [Find out SteamID64](/tutorials/gameserver/steamid64-find-out). If you installed Steam in a different directory, the `userdata` folder is located there instead.

## Upload the savegame

1. **Stop the server**\
   Stop your server via the dashboard. While the server is running it writes to the save files itself.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open the directory**\
   Navigate to the following directory:

   ```text
   /StarRupture/Saved/SaveGames/
   ```

   > [!NOTE]
   > If the folder does not exist yet, start the server once so the folder structure is created. Stop it again afterwards before uploading the files.

4. **Create the session folder**\
   Create a folder there named exactly like the **Save folder** field in the **Config Editor**, or choose a new name and enter it there in step 7. The name may be up to 20 characters long and may only consist of letters, digits, `_` and `-`.

5. **Upload the files**\
   Upload the `.sav` file and the matching `.met` file of your save into that folder.

6. **Rename the files**\
   Rename both files so they match the **Save file** field in the **Config Editor**:

   ```text
   AutoSave0.sav
   AutoSave0.met
   ```

   > [!WARNING]
   > The base name has to be identical for both files. `AutoSave0.sav` together with `MySave.met` will not work.

7. **Adjust the Config Editor**\
   Open the **Config Editor** in the dashboard and set the following in the **Save** section:

   | Field | Setting |
   |-------|---------|
   | **Save folder** | Your folder name |
   | **Load save** | on |
   | **Save file** | `AutoSave0.sav` |
   | **Create a new world on start** | off |

8. **Start the server**\
   Save the settings and start your server. Your uploaded save is now loaded on startup.

> [!IMPORTANT]
> **Create a new world on start** has to be off. If the switch stays on, the server creates a fresh world on every start and overwrites your uploaded save.

## Create a new world

If you want to start with a completely new world instead, proceed as follows:

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Enable a new world**\
   Open the **Config Editor**, enter the desired name in the **Save folder** field of the **Save** section, turn **Create a new world on start** on and **Load save** off. Save the settings.

3. **Start the server**\
   Start your server. It now creates a new world.

4. **Join the server**\
   Connect to your server, see [Join server](/tutorials/gameserver/starrupture/join-server).

5. **Save the world**\
   Press `ESC` in game and select **Save**. Only this actually writes the new world to the server as a save.

6. **Disconnect and stop the server**\
   Leave the server and stop it afterwards via the dashboard.

7. **Reset the values**\
   In the **Config Editor**, turn **Create a new world on start** off again and **Load save** on again. Save the settings.

8. **Start the server**\
   Start your server again. From now on your new world is loaded on every start and progress is kept.

> [!IMPORTANT]
> Do not forget this last step. If **Create a new world on start** stays on, the world you just created is replaced by a fresh one on the next server start.

> [!NOTE]
> The server saves automatically while running. How often is set in the **Auto save every** field of the **Config Editor** – the value is given in seconds.
