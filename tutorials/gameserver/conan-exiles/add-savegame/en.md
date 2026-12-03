---
slug: "add-savegame"
language: "en"
title: "How to Upload a Savegame to Your Conan Exiles Server"
description: "Upload a savegame to a Conan Exiles server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["conan-exiles"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Savegame"
sort: 3
related: ["gameserver/conan-exiles/add-admin", "gameserver/conan-exiles/add-mods", "gameserver/conan-exiles/change-map", "gameserver/conan-exiles/change-max-players"]
---

You can transfer your local savegame to your server and continue playing there. Since Conan Exiles Enhanced, your server has exactly one world, stored in the `game_0.db` file in the `ConanSandbox/Saved/` folder. The Isle of Siptah is part of this world.

> [!WARNING]
> Uploading will overwrite the existing savegame on the server. Create a backup beforehand if you want to keep the current savegame.

## Via the dashboard

1. **Open Worlds**\
   Open the dashboard of your server and navigate to **Worlds**.

2. **Upload savegame**\
   Click **Replace** (or **Upload** if there is no world on the server yet) and select your `.db` file or a `.zip` archive containing it. If your file is named `game.db` or `game_1.db`, `game_2.db` and so on, it is renamed to `game_0.db` automatically.

3. **Start the server**\
   Your server is stopped for the replacement. Start it afterwards if it does not start again on its own.

## Via SFTP

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Upload savegame**\
   Rename your savegame file to `game_0.db` and upload it to the following directory on the server:

   ```text
   /ConanSandbox/Saved/game_0.db
   ```

   If your savegame comes with the files `game_0.db-wal` and `game_0.db-shm` (or with the name of your file), rename them the same way and upload them too.

4. **Start the server**\
   Start your server. Your savegame will now be loaded.

> [!TIP]
> You can find your local savegame on your PC in the Conan Exiles installation directory under `ConanSandbox/Saved/`.

> [!NOTE]
> Old saves of the formerly separate Isle of Siptah map (`DLC_Siptah.db`) cannot be taken over.
