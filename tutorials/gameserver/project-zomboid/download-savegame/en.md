---
slug: "download-savegame"
language: "en"
title: "How to Download the Savegame of Your Project Zomboid Server"
description: "Download a savegame from a Project Zomboid server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["project-zomboid"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Download Savegame"
sort: 8
related: ["gameserver/project-zomboid/change-server-name", "gameserver/project-zomboid/create-backup", "gameserver/project-zomboid/enable-server-list", "gameserver/project-zomboid/join-server"]
---

You can download your server's savegame to your PC at any time – for example as an additional backup, to archive it, or to move it to another server.

> [!WARNING]
> Stop your server before downloading the files. The server writes the savegame when it shuts down and, if a value is set under **Auto save every** in the **Config Editor**, additionally at that interval. If you download while the server is running, you get an outdated, incomplete or corrupted savegame.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open the directory**\
   Go to the following directory:

   ```text
   /.cache/Saves/Multiplayer/
   ```

4. **Download the files**\
   Download the complete savegame folder from this directory to your PC. The folder contains the entire savegame of your server – always download it in full, not just individual files from it.

5. **Start the server**\
   Start your server again.

> [!TIP]
> **Find the right folder**\
> The `Multiplayer/` directory contains one folder per savegame. Your server uses the folder with the same name as its save, `ProjectZomboid` by default. You can see the name in the dashboard in the **Config Editor** in **Expert mode** in the **Save name** field.

> [!TIP]
> Without SFTP, go to **Worlds** in the dashboard: there you download the world to your PC via **Download**.

> [!TIP]
> **Restore the savegame**\
> If you want to transfer the savegame back to a server later, follow the guide [Add savegame](/tutorials/gameserver/project-zomboid/add-savegame).

> [!NOTE]
> **Regular backups**\
> For automatic or regular backups you can also use the backup function: [Create backup](/tutorials/gameserver/project-zomboid/create-backup).
