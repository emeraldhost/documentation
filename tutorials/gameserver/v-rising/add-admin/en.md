---
slug: "add-admin"
language: "en"
title: "How to Add an Admin to Your V Rising Server"
description: "Step-by-step instructions on how to add an admin to your V Rising server."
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
short_title: "Add Admin"
sort: 1
related: ["gameserver/v-rising/add-mods", "gameserver/v-rising/download-savegame", "gameserver/v-rising/install-bepinex", "gameserver/v-rising/add-savegame"]
---

The admins of your V Rising server are listed in the file `adminlist.txt` in the `save-data/Settings` folder, one SteamID64 per line. The easiest way to edit the list is the **Config Editor**.

> [!TIP]
> Here you will find instructions on how to find your [SteamID64](/tutorials/gameserver/steamid64-find-out).

## Add an admin in the Config Editor

1. **Open the dashboard**\
   Open the dashboard of your V Rising server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter the SteamID64**\
   Under **Player lists**, enter the player's SteamID64 in the **Admins** list. For several admins, add each SteamID64 as its own entry.

4. **Restart the server**\
   Save the change and restart your server so it takes effect.

> [!NOTE]
> If the **Config Editor** shows a note pointing to the player page instead of the list, manage the admins in the dashboard under **Players**.

## Add an admin via the file

1. **Open the file**\
   Open the **File Manager** in the dashboard or connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection) and open the file `save-data/Settings/adminlist.txt`.

2. **Enter the SteamID64**\
   Add the SteamID64 on a new line. For several admins, put each SteamID64 on its own line.

3. **Restart the server**\
   Save the file and restart your server so the change takes effect.

## Log in as admin in the game

The entry in the admin list does not unlock the admin commands yet. Open the console in the game and log in as admin with this command:

```text
adminauth
```

After that you can use admin commands such as `kick` or `banuser`, see [Kick and ban players](/tutorials/gameserver/v-rising/kick-ban-players).
