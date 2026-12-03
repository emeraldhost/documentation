---
slug: "reset-world"
language: "en"
title: "How to Reset the World of Your Enshrouded Server"
description: "Reset the world of an Enshrouded server"
tags: []
date: "2026-08-13"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Reset World"
sort: 14
related: ["gameserver/enshrouded/join-server", "gameserver/enshrouded/kick-ban-players", "gameserver/enshrouded/performance-problems-on-enshrouded-servers", "gameserver/enshrouded/read-server-log"]
---

You get a fresh world in the dashboard on the **Worlds** page with **Reset**. The dashboard deletes your world, and on the next start the server automatically creates a new one.

> [!IMPORTANT]
> Resetting removes your current world for good: all bases and buildings, every change to the terrain, all chests including their contents and your entire progress in the world. The world's automatic backups are deleted as well. So always create a backup **first** – without one there is no way back to your old state.

## Reset the world

1. **Open Worlds**\
   Open your server's dashboard and click **Worlds** in the left sidebar.

2. **Choose Reset**\
   Click **Reset** on the card of your world. The **Reset world** dialog opens.

3. **Create a backup**\
   Leave **Create a backup first** turned on so the dashboard saves your whole server before it deletes the world. You can also download the save to your PC first: [Download savegame](/tutorials/gameserver/enshrouded/download-savegame).

4. **Confirm**\
   Choose whether the server should start again afterwards, and confirm. If your server is running, the dashboard stops it briefly for this. On the next start it creates a new world. As soon as `[Session] 'HostOnline' (up)!` appears in the console you can join.

You can find more about the **Worlds** page under [Manage Worlds](/tutorials/gameserver/manage-worlds).

## Reset the world via SFTP

1. **Stop the server**\
   Stop your server via the dashboard. A running server regularly writes the world back to disk – never delete the files while it is running.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Delete the save**\
   Navigate to the `savegame` folder and delete the world file `world0.ksd`. In the `backup` subfolder, also delete the automatic backups `world0.ksd.backup-0` to `world0.ksd.backup-9`. You can keep the `savegame` folder itself.

4. **Start the server**\
   Start your server via the dashboard. It creates a new world while booting up.

> [!WARNING]
> Only delete the files of the world. The file `enshrouded_server.json` sits in the main directory and holds your complete server configuration – deleting it also wipes your roles and passwords.

## What is gone and what stays

| Gone | Stays |
|------|-------|
| Bases and buildings | Your character with level, skills and backpack |
| Changes to the terrain | The server configuration in `enshrouded_server.json` |
| Chests and their contents | Roles and passwords |
| Your entire progress in the world | The backups you created earlier |

> [!NOTE]
> Only the progress of the world is stored on the server. Your character – level, skill points and the contents of your backpack – is saved on your own machine. So you enter the new world with your usual character, but without a base and without any storage.

> [!TIP]
> If the new world should run under different rules, change the [difficulty](/tutorials/gameserver/enshrouded/adjust-difficulty) before you start the server again.

> [!TIP]
> **Restoring the old world**\
> If you created a backup before resetting, you restore it via the dashboard: [Create Backup](/tutorials/gameserver/enshrouded/create-backup). If you downloaded the save to your PC instead, upload it again: [Add savegame](/tutorials/gameserver/enshrouded/add-savegame).
