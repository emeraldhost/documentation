---
slug: "download-savegame"
language: "en"
title: "How to Download the Savegame of Your Icarus Server"
description: "Download a savegame from an Icarus server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["icarus"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Download Savegame"
sort: 5
related: ["gameserver/icarus/change-server-name", "gameserver/icarus/create-backup", "gameserver/icarus/join-server", "gameserver/icarus/set-admin-password"]
---

You can download your server's prospect to your PC at any time, for example as an extra backup, to archive it, or to move it to another server.

> [!WARNING]
> Stop your server before downloading the files. While the server is running, it saves regularly, otherwise you would download an incomplete or corrupted save.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open the directory**\
   Navigate to the following directory:

   ```text
   /Icarus/Saved/PlayerData/DedicatedServer/Prospects/
   ```

4. **Download the prospect file**\
   Download the `<YourProspect>.json` file to your PC. Every prospect is a single `.json` file that contains the complete save.

5. **Start the server**\
   Start your server again.

> [!TIP]
> You can see which prospect is loaded on start in the dashboard in the **Config Editor**, in the **Load prospect** field in the **Prospects** section. It contains the file name of your prospect without `.json`. If the field is empty and the **Resume last prospect** switch is on (default), the server resumes the prospect played last. Its name is shown in the **Last played prospect** field in **Expert mode**.

> [!TIP]
> **Restoring the savegame**\
> If you want to transfer the save back to a server later, follow the guide [Add savegame](/tutorials/gameserver/icarus/add-savegame).

> [!NOTE]
> **Regular backups**\
> For automatic or regular backups you can also use the backup function: [Create backup](/tutorials/gameserver/icarus/create-backup).
