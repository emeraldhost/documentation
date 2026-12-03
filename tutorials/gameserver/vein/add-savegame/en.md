---
slug: "add-savegame"
language: "en"
title: "How to Add a Savegame to Your VEIN Server"
description: "Upload a savegame to a VEIN server"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["vein"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Savegame"
sort: 2
related: ["gameserver/vein/add-admin", "gameserver/vein/create-backup", "gameserver/vein/download-savegame", "gameserver/vein/enable-whitelist"]
---

You can transfer your local savegame to your server and continue playing there. Your server always loads exactly one save, the file `Server.vns`.

> [!WARNING]
> Uploading will overwrite the existing savegame on the server. Create a backup beforehand if you want to keep the current savegame.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Upload savegame**\
   Upload your `.vns` file to the following directory on the server. If it has a different name, rename it to `Server.vns` first, the server does not load other `.vns` files:

   ```text
   /Vein/Saved/SaveGames/
   ```

4. **Start the server**\
   Start your server. Your savegame will now be loaded.

> [!TIP]
> Alternatively, upload the file in the dashboard on the **Worlds** or **Saves** page. The dashboard renames it to `Server.vns` automatically, see [Manage worlds and saves](/tutorials/gameserver/manage-worlds).

> [!TIP]
> You can find your local savegame on your PC in the Steam directory at `<Steam>\steamapps\common\VEIN\Saved\SaveGames\`.
