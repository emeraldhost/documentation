---
slug: "download-world"
language: "en"
title: "How to Download the World of Your Minecraft Java Edition Server"
description: "Download a world from a Minecraft Java Edition server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Download World"
sort: 9
related: ["gameserver/minecraft/disable-nether", "gameserver/minecraft/disable-locator-bar", "gameserver/minecraft/enable-whitelist", "gameserver/minecraft/fix-server-crashes"]
---

You can download your server's world to your PC at any time, for example as an extra backup, to archive it, or to move it to another server.

## Download the world via the Worlds page

1. **Open Worlds**\
   Open your server's dashboard and select **Worlds** in the left sidebar. It lists all worlds on your server.

2. **Choose Download**\
   Open the menu (**…**) in the row of the world and choose **Download**. The download dialog of the world opens, for the world `world` e.g. with the title **Download world**.

   !["Worlds" page with the menu of the world world open, the "Download" entry is highlighted](images/01-welten-menue.en.webp)

3. **Create the archive**\
   Click **Create archive**. We pack the world into an archive in the format `.tar.gz`. While the archive is being packed, the dialog shows **Creating the archive**.

   !["Download world" dialog with the save-all hint, the "Create archive" button is highlighted](images/02-world-herunterladen.en.webp)

4. **Download the archive**\
   Once the archive is ready, the dialog shows the file name under **Archive**, the **Size** and, under **Link**, how long the archive is still available ("Valid for …"). Click **Download** and the download starts in your browser.

> [!NOTE]
> **The server does not have to be stopped**\
> If your server is running, the archive holds the state of the last save. For the freshest state, enter `save-all` in the [console](/tutorials/gameserver/use-console) first, the dialog points this out as well.

> [!NOTE]
> The Nether and the End belong to their world and are downloaded together with it.

> [!IMPORTANT]
> The archive stays available for 30 minutes. After that it is gone and you create a new one if needed.

## Alternative: download the world via SFTP

1. **Stop the server**\
   Stop your Minecraft Java Edition server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open the directory**\
   Go to the main folder of your server, the world folder is located there.

4. **Download the world folder**\
   Download the complete world folder to your PC, by default it is called `world`. If you run several worlds in parallel, download each of the world folders separately.

5. **Start the server**\
   Start your server again.

> [!TIP]
> You can see which world is currently loaded in the `server.properties` file in the main folder of your server, or on the **Worlds** page. The `level-name=` entry contains the name of the world folder:
>
> ```text
> level-name=world
> ```

> [!TIP]
> **Restoring the world**\
> If you want to transfer the world back to a server later, follow the guide [Upload world](/tutorials/gameserver/minecraft/upload-world).

> [!NOTE]
> **Regular backups**\
> For automatic or regular backups you can also use the backup function: [Create backup](/tutorials/gameserver/minecraft/create-backup).
