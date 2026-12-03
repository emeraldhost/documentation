---
slug: "add-savegame"
language: "en"
title: "How to Add a Savegame to Your RuneScape: Dragonwilds Server"
description: "Upload a savegame to a RuneScape Dragonwilds server"
tags: []
date: "2026-04-01"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["runescape-dragonwilds"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Savegame"
sort: 1
related: ["gameserver/runescape-dragonwilds/create-backup", "gameserver/runescape-dragonwilds/create-custom-world", "gameserver/runescape-dragonwilds/download-savegame", "gameserver/runescape-dragonwilds/set-admin-password"]
---

You can upload an existing singleplayer world to your server.

## Find savegame

Your local savegame can be found on your PC at:

```text
%LOCALAPPDATA%\RSDragonwilds\Saved\SaveGames
```

> [!TIP]
> Press `Windows + R` and enter `%LOCALAPPDATA%\RSDragonwilds\Saved\SaveGames` to open the folder directly.

The world file has the `.sav` extension.

> [!TIP]
> Without SFTP, go to **Saves** in the dashboard: there you upload the `.sav` file via **Upload**, also as a ZIP archive.

## Upload savegame

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Upload savegame**\
   Upload the `.sav` file to the following directory on the server:

   ```text
   /RSDragonwilds/Saved/SaveGames/
   ```

4. **Remove other saves**\
   On startup, the server always loads the `.sav` file in this directory that was saved last. If there are other `.sav` files, download them to your PC and delete them from the directory, see [Load a different world](/tutorials/gameserver/runescape-dragonwilds/reset-world#load-a-different-world).

5. **Set world name (optional)**\
   Open the **Config Editor** in the dashboard and, in the **General** section, enter the filename of your savegame (without `.sav`) in the **World name** field. This keeps the name in the dashboard in line with the world that is loaded.

6. **Start the server**\
   Start your server.

> [!WARNING]
> If there is already a `.sav` file with the same name on the server, uploading overwrites it.
