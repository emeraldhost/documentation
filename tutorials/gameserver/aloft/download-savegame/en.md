---
slug: "download-savegame"
language: "en"
title: "How to Download the Savegame of Your Aloft Server"
description: "Download the savegame from an Aloft server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["aloft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Download Savegame"
sort: 7
related: ["gameserver/aloft/change-server-name", "gameserver/aloft/create-backup", "gameserver/aloft/join-server", "gameserver/aloft/kick-ban-players"]
---

You can download your server's savegame to your PC at any time – for example as an additional backup, to archive it, or to move it to another server.

> [!WARNING]
> Stop your server before downloading the files. While the server is running it saves regularly – otherwise you would download an incomplete or corrupted savegame.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open the directory**\
   Navigate to the following directory. If there are several `Data` folders with a number, take the one with the highest number:

   ```text
   /.wine/drive_c/users/container/AppData/LocalLow/Astrolabe Interactive/Aloft/Data06/Saves/
   ```

4. **Download the files**\
   Download the `w_Aloft` folder completely to your PC. This is your server's world. The safest approach is to transfer the entire folder so that no part of the savegame is missing.

5. **Start the server**\
   Start your server again.

> [!TIP]
> **Restoring the savegame**\
> If you want to transfer the savegame back to a server later, follow the guide [Add savegame](/tutorials/gameserver/aloft/add-savegame).

> [!NOTE]
> **Regular backups**\
> For automatic or regular backups you can also use the backup function: [Create backup](/tutorials/gameserver/aloft/create-backup).
