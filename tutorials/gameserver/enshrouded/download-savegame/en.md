---
slug: "download-savegame"
language: "en"
title: "How to Download the Savegame of Your Enshrouded Server"
description: "Download a savegame from an Enshrouded server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Download Savegame"
sort: 7
related: ["gameserver/enshrouded/control-automatic-updates", "gameserver/enshrouded/create-backup", "gameserver/enshrouded/enable-text-chat", "gameserver/enshrouded/enable-voice-chat"]
---

You can download your server's save to your PC at any time – for example as an extra backup, to archive it, or to move it to another server. The world of your server is the file `world0.ksd` in the `savegame` folder.

## Download the save in the dashboard

1. **Open Worlds**\
   Open your server's dashboard and click **Worlds** in the left sidebar.

2. **Choose Download**\
   Click **Download** on the card of your world.

3. **Include backups (optional)**\
   Without further options you download the world as a single file. If you turn on **Include backups**, the dashboard also packs the automatic backups from the `savegame/backup` folder into an archive.

4. **Download**\
   Follow the steps in the dialog. If your server is running, the dialog shows you whether the dashboard stops it briefly for a complete copy or whether the download holds the state of the last save.

You can find more about the **Worlds** page under [Manage Worlds](/tutorials/gameserver/manage-worlds).

## Download the save via SFTP

> [!WARNING]
> Stop your server before downloading the file. While the server is running it saves regularly, so you would end up downloading an incomplete or corrupted save.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open the directory**\
   Navigate to the `savegame` folder.

4. **Download the file**\
   Download the file `world0.ksd` to your PC. The `backup` subfolder also holds the last 10 automatic states as `world0.ksd.backup-0` to `world0.ksd.backup-9`.

5. **Start the server**\
   Start your server again.

> [!TIP]
> **Restoring the save later**\
> If you want to transfer the save back to a server later on, follow the guide [Add savegame](/tutorials/gameserver/enshrouded/add-savegame).

> [!NOTE]
> **Regular backups**\
> For automatic or regular backups you can also use the backup function: [Create backup](/tutorials/gameserver/enshrouded/create-backup).
