---
slug: "add-savegame"
language: "en"
title: "How to Add a Savegame to Your Aloft Server"
description: "Upload a savegame to an Aloft server"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["aloft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Savegame"
sort: 3
related: ["gameserver/aloft/activate-private-islands", "gameserver/aloft/add-admin", "gameserver/aloft/change-number-of-islands", "gameserver/aloft/change-server-name"]
---

You can transfer your local savegame to your server and continue playing there. In Aloft, a world is a folder whose name starts with `w_`.

## Find your savegame

You can find your Aloft savegames on your PC at:

```text
%USERPROFILE%\AppData\LocalLow\Astrolabe Interactive\Aloft\
```

Open the `Data` folder with the highest number there (e.g. `Data06`) and the `Saves` folder inside it. Each world is in its own `w_<worldname>` folder.

## Upload the savegame

> [!WARNING]
> Stop your server before uploading files, otherwise they will be overwritten by the server.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open the target folder**\
   Navigate to the following directory. If there are several `Data` folders with a number, take the one with the highest number:

   ```text
   /.wine/drive_c/users/container/AppData/LocalLow/Astrolabe Interactive/Aloft/Data06/Saves/
   ```

4. **Upload the savegame**\
   Your server always loads the world in the `w_Aloft` folder. Rename or delete the existing `w_Aloft` folder, upload your world folder and rename it to `w_Aloft`.

> [!WARNING]
> Existing files in the target directory will be overwritten. Create a backup beforehand if you want to keep the current world.

5. **Start the server**\
   Start your server. Your savegame will now be loaded.

> [!NOTE]
> If your server does not find a `w_Aloft` folder on start, it creates a new world. In that case, check the folder name.
