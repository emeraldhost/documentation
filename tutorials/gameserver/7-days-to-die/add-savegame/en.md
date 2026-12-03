---
slug: "add-savegame"
language: "en"
title: "How to Add a Savegame to Your 7 Days to Die Server"
description: "Upload a savegame to a 7 Days to Die server"
tags: []
date: "2026-03-18"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["7-days-to-die"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Savegame"
sort: 4
related: ["gameserver/7-days-to-die/add-admin", "gameserver/7-days-to-die/add-mods", "gameserver/7-days-to-die/change-map", "gameserver/7-days-to-die/create-backup"]
---

You can upload an existing singleplayer world to your server.

## Find savegame

Your local savegame can be found on your PC at:

```text
%AppData%/7DaysToDie/
```

There are two important folders:

- `GeneratedWorlds/` – contains the world data (terrain, buildings)
- `Saves/` – contains the save files (player progress, placements)

## Upload savegame

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Upload world data**\
   Upload the folder of your world from `GeneratedWorlds/` to the following directory on the server:

   ```text
   /.local/share/7DaysToDie/GeneratedWorlds/
   ```

4. **Upload save data**\
   `Saves/` contains one folder per world with your saves inside. Upload the folder of your world including the save to the following directory on the server:

   ```text
   /.local/share/7DaysToDie/Saves/
   ```

5. **Enter world and save**\
   In the dashboard, open the **Config Editor** and click the **World** category on the left under **Settings**. Enter the name of your world folder in the **World** field and the name of your save folder in the **Save name** field. For the save name, only letters, digits, spaces, `_`, `.` and `-` are allowed. Then click **Review and save**.

   Alternatively, open the file `serverconfig.xml` via SFTP and adjust the following values:

   ```xml
   <property name="GameWorld" value="YourWorldName"/>
   <property name="GameName" value="YourSaveName"/>
   ```

   Replace `YourWorldName` with the name of your world folder and `YourSaveName` with the name of your save folder.

6. **Start the server**\
   Start your server.

> [!WARNING]
> The folder names must exactly match the **World** and **Save name** values (in `serverconfig.xml`: `GameWorld` and `GameName`).
