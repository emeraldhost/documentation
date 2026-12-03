---
slug: "change-number-of-islands"
language: "en"
title: "How to Change the Number of Islands on an Aloft Server"
description: "Step-by-step instructions on how to change the number of islands on your Aloft server"
tags: []
date: "2025-10-13"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["aloft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Number of Islands"
sort: 4
related: ["gameserver/aloft/add-admin", "gameserver/aloft/add-savegame", "gameserver/aloft/change-server-name", "gameserver/aloft/create-backup"]
---

> [!IMPORTANT]
> The number of islands only applies when the world is created: on the first start or after its world folder was deleted. An existing world stays as it is.

1. **Open the Config Editor**\
   Open the dashboard of your Aloft server and click **Config Editor** in the left sidebar.

2. **Find island setting**\
   On the left under **Settings**, click the **New world** category. There you find the **Number of islands** setting.

3. **Change value**\
   Choose **Normal** (default), **Many** or **Very many**. In the same category you also set how many islands start out corrupted (**Corrupted islands**) and whether the new world starts in **Creative mode**.

4. **Review and save**\
   Click **Review and save**. If your server is running, choose **Restart** under **When saving** in the **Save changes** dialog and confirm with **Stop, save and start**.

## Create a new world with the new number of islands

If your server already has a world, you have to delete it so that a new world with the new setting is created on the next start.

> [!WARNING]
> Your previous world is lost in the process. Create a [backup](/tutorials/gameserver/aloft/create-backup) first or download it, see [Download savegame](/tutorials/gameserver/aloft/download-savegame).

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Delete the world folder**\
   Open the following folder via [SFTP](/tutorials/gameserver/establish-sftp-connection). If there are several `Data` folders with a number, take the one with the highest number, e.g. `Data06`:

   ```text
   /.wine/drive_c/users/container/AppData/LocalLow/Astrolabe Interactive/Aloft/Data06/Saves/
   ```

   Delete the `w_Aloft` folder in it. This is your server's world folder.

3. **Start the server**\
   Start your server. It now creates a new world with the settings from the **New world** category.
