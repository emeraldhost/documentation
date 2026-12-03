---
slug: "add-savegame"
language: "en"
title: "How to Add a Savegame to Your V Rising Server"
description: "Step-by-step instructions on how to add a savegame to your V Rising server."
tags: []
date: "2025-11-04"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["v-rising"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Savegame"
sort: 5
related: ["gameserver/v-rising/download-savegame", "gameserver/v-rising/install-bepinex", "gameserver/v-rising/change-game-settings", "gameserver/v-rising/change-save-interval"]
---

> [!CAUTION]
> When you add a new savegame, **your current game progress will be overwritten** and **cannot be restored**.
> Be sure to create a **backup** if you want to reuse your current save game later.

> [!NOTE]
> You can find a local save game in the following directory on your PC: ```C:\Users\<username>\AppData\LocalLow\Stunlock Studios\VRising\Saves```

Your server stores every save in its own folder under `save-data/Saves/v4`. Which folder it loads is set by the **Save name** field in the **Config Editor** under **Server and saving** (default: `world1`).

1. **Open the dashboard**\
   Open the dashboard of your V Rising server.

2. **Stop server**\
   Stop your V Rising server.

3. **Navigate to folder**\
   Open the **File Manager** or connect via [SFTP](/tutorials/gameserver/establish-sftp-connection) and navigate to the ```save-data/Saves/v4``` folder.

4. **Open savegame folder**\
   Open the folder whose name is shown in the **Save name** field.

5. **Upload files**\
   Delete the existing files and upload the new files for your desired save game.

6. **Restart server**\
   Restart your server for the changes to take effect.

> [!TIP]
> If you want to keep your current save, upload the savegame into a new folder under `save-data/Saves/v4` instead and enter its name in the **Save name** field. Letters, digits, `_`, `.` and `-` are allowed. The old save is kept.
