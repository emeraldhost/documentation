---
slug: "configure-automatic-backups"
language: "en"
title: "How to Set Up Automatic Backups on Your Space Engineers Server"
description: "Set up automatic backups on a Space Engineers server"
tags: []
date: "2026-07-08"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["space-engineers"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Configure Automatic Backups"
sort: 7
related: ["gameserver/space-engineers/change-server-description", "gameserver/space-engineers/change-server-name", "gameserver/space-engineers/download-world", "gameserver/space-engineers/enable-experimental-mode"]
---

Your server automatically saves the world at regular intervals and creates a backup each time. Here is how to set how often this happens.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Turn on auto save**\
   In the **Server** section, the **Auto save** switch must be turned on. This is the default. Only then does the Config Editor show the **Save every** field.

4. **Set the interval**\
   Enter the desired interval in minutes in the **Save every** field – this is how often the server saves the world (`1` to `999`, default: `5`). After every successful save, the server creates a backup in the `/config/Saves/World/Backup/` folder.

5. **Restart the server**\
   Save the settings and restart your server for the changes to take effect.

> [!NOTE]
> The dashboard writes **Auto save** and **Save every** into the configuration and into your world as `EnableSaving` and `AutoSaveInMinutes` on every start. Changing these entries directly in a file therefore has no effect. Keep **Auto save** turned on so your server saves regularly.

To learn how to restore your world from one of these backups and how many backups your server keeps, see [Restore an Automatic Backup](/tutorials/gameserver/space-engineers/restore-automatic-backup).

> [!TIP]
> You can also create a manual backup at any time via the [backup function](/tutorials/gameserver/create-backup) in the dashboard.
