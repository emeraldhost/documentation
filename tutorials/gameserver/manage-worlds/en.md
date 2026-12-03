---
slug: "manage-worlds"
language: "en"
title: "How to Manage Worlds and Saves on Your Game Server"
description: "Switch, create, upload, download, reset and delete worlds and saves in your game server's dashboard"
tags: []
date: "2026-12-01"
visibility: "public"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Manage Worlds"
sort: 12
related: ["gameserver/create-backup", "gameserver/manage-players", "gameserver/establish-sftp-connection", "gameserver/minecraft/upload-world"]
---

On the **Worlds** page you manage the worlds of your game server without moving files by hand. You choose which world the server loads, create new worlds, upload your own or save them to your PC. For games that talk about saves, the page is called **Saves** and works the same way.

## Which games have the page

We set up the world manager for each game individually, because every game stores its worlds differently. Whether it exists for your game, you see in the left sidebar of your server's dashboard: the entry **Worlds** or **Saves** is there. If it is missing, the world manager is not available for your game yet or you lack the right permission.

The range of functions also depends on the game. Some games have exactly one world per server, others as many as you like. Some create new worlds from a seed, a start value from which the game calculates the landscape, others do not. The page always shows you only the actions your game supports.

Many games also have their own guides, e.g. [Upload a world for Minecraft](/tutorials/gameserver/minecraft/upload-world), [Download a world for Minecraft](/tutorials/gameserver/minecraft/download-world), [Delete a world for Minecraft](/tutorials/gameserver/minecraft/delete-world) or [Reset the world for Valheim](/tutorials/gameserver/valheim/reset-world). Have a look in your game's category.

## Prerequisites

- You need the team permission **Worlds**. Without it, you do not see the entry in the sidebar.
- To upload, you also need the permission **File Browser**.
- For the **Create a backup first** option you need the permission **Backups** and a free backup slot.
- If your server has expired, the dashboard sends you back to the **Overview**. The page is only available again after renewal.

To learn how to assign permissions, see [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).

## Open the page

Open your server's dashboard and click **Worlds** or **Saves** in the left sidebar. Below the description it says which world the server currently loads. On a phone you also see at the top whether your server is online and how many worlds are on it.

!["Worlds" page with the buttons "Upload" and "New world" (1), the world "world" with the status "Active" (2) and the menu (…) of the row "Testwelt" (3) highlighted](images/01-weltenliste.en.webp)

The table shows each world with **Name**, **Path**, **Status**, **Size** and **Last changed**. In the **Status** column you find:

| Status | Meaning |
| --- | --- |
| **Active** | This is the standard world. The server loads it on start. |
| **Running now** | The server has this world loaded right now. |
| **From next start** | This world is loaded on the next start. |
| **Created on the next start** | The world has been set up, the game creates it on the next start. |
| **Incomplete** | Files are missing. You can only download or delete this world. |
| **Old format** | The world is still in the old format. The server converts it to the new format on its next start. |
| **In progress** | An operation is running for this world right now. |

Each row has a menu (**…**) on the right with the actions for that world.

## How the world manager works

Many games only read their world on start. To switch, rename, reset, restore or delete, and for some games also to download, the dashboard therefore stops the server briefly. This never happens without asking: the dialogs show you under **What happens** which steps follow, and the buttons say exactly what happens, e.g. **Stop, switch and start**. Connected players are briefly disconnected.

Most dialogs have two switches:

- **Create a backup first**\
  Backs up the whole server into a free backup slot before anything changes. You then find the backup under **Backups**.
- **Start the server again afterwards**\
  Starts the server automatically after the operation. If the switch is off, the server stays stopped until you start it.

Only one operation runs on a server at a time. You see its progress directly in the world's row. While an operation is running, you cannot start or restart the server, stopping still works.

> [!WARNING]
> Without a backup, deleting, resetting and replacing cannot be undone. Keep **Create a backup first** switched on if the world matters to you. If all backup slots are used, delete an old backup under **Backups** first.

## Set the standard world or switch worlds

The standard world is the world your server loads on start. In a world's menu (**…**) you have two options:

| Action | What happens |
| --- | --- |
| **Set as standard** | The world applies from the next start. A running server keeps running. For some games, e.g. Minecraft, the entry is only in the menu while the server is stopped. |
| **Switch now** | The dashboard stops the server, switches the world and starts it again. |

1. **Open the menu**\
   Click the menu (**…**) in the row of the world you want.

2. **Choose the action**\
   Select **Set as standard** or **Switch now**. When switching, a dialog opens and shows how many players are currently connected.

   ![Open menu (…) of the world "Testwelt" on the running server with the entry "Switch now" highlighted (1)](images/02-menue-jetzt-wechseln.en.webp)

3. **Confirm**\
   Click **Stop, switch and start**, or **Switch and start** if the server is stopped.

   !["Switch to Testwelt" dialog with the note that 2 players are connected and will be disconnected, the "What happens" section (1) and the "Stop, switch and start" button (2) highlighted](images/03-welt-wechseln-bestaetigen.en.webp)

> [!NOTE]
> In some games you choose the running world in the game itself, or the server always loads the most recently saved world. Then these two actions are missing, and the page description tells you how your game chooses the world.

## Create a new world

1. **Open the dialog**\
   Click **New world** or **New save** at the top.

2. **Enter a name**\
   Enter a name under **Name**. The dialog shows which characters your game allows and checks right away whether the name is free.

   !["Create new world" dialog with the name "Adventure" (1), the seed 123456789 (2) and the enabled switch "Set as standard afterwards" (3)](images/04-neue-welt.en.webp)

3. **Enter a seed (optional)**\
   If your game supports a seed, you can enter it in the **Seed** field. The field is optional.

4. **Choose when it loads**\
   With **Set as standard afterwards** and, where offered, **When should it load?** you decide whether the new world is loaded **On the next start** or right away with **Switch now**.

5. **Create it**\
   Click **Create world** or the button that names the process, e.g. **Create and restart**.

The game creates the world itself on start. Depending on the game, it may take a moment until it fully appears in the list.

## Upload a world

You bring a world from singleplayer or from another server onto your server with **Upload**.

1. **Open the upload dialog**\
   Click **Upload** at the top. The **Upload world** dialog opens and shows which file your game expects and where to find it on your PC.

2. **Choose the file**\
   Click **Choose file** or drag the file into the **Drop the file here** area. Below the area you see the maximum size per file.

   !["Upload world" dialog with the "Drop the file here" field highlighted, including the "Choose file" button and the upload limit "Up to 5 GB per file"](images/05-welt-hochladen.en.webp)

3. **Upload**\
   Click **Upload**. Keep the window open until the upload is done. Nothing changes on the server until then.

4. **Answer follow-up questions**\
   If a world with this name exists already, choose **Replace** or **New name**. With **New name** both worlds stay. If the file's structure does not fit your game, the **Structure does not fit** dialog shows you what is missing.

> [!TIP]
> If your world is larger than the upload limit, upload it via SFTP. The upload dialog shows the right folder on the server under **Upload larger worlds via SFTP**. To learn how to connect, see [Establish an SFTP connection](/tutorials/gameserver/establish-sftp-connection).

## Download a world

1. **Start the download**\
   In the world's menu (**…**), select **Download**.

2. **Create the archive**\
   Click **Create archive**. The dashboard packs the world into an archive in `.tar.gz` format. If your game keeps its own backups, you can add them to the archive with **Include backups**.

   !["Download Testwelt" dialog with the note about the .tar.gz archive, the note to enter save-all in the console first while the server is running, and the "Create archive" button highlighted](images/06-archiv-erstellen.en.webp)

3. **Download the archive**\
   As soon as **Archive ready** appears, click **Download**. The archive then stays available for 30 minutes, and the dialog shows the remaining time.

If your server is running, depending on the game the dashboard either stops it briefly for a complete copy, or the archive holds the state of the last save. The dialog tells you what happens for your game, and for some games it names a command to save in the console first. Some games are downloaded as a single file without **Include backups**, only with the backups an archive is created. On Windows 11 you open the archive with a double click, otherwise e.g. with 7-Zip.

## Rename a world

1. **Choose rename**\
   In the world's menu (**…**), select **Rename**.

2. **Enter the new name**\
   Enter the new name under **New name**. If it is your standard world, the dashboard also writes the new name into the settings so the server keeps loading it.

3. **Confirm**\
   Click **Rename** or, if the server has to be stopped for it, **Stop, rename and start**.

## Reset a world

With **Reset** you delete a world, and the game creates a new one on the next start. This is useful if you want to start over with your fellow players.

1. **Choose reset**\
   In the world's menu (**…**), select **Reset**. The **Reset world** dialog opens.

2. **Choose the scope (if offered)**\
   For some games you choose under **Scope** how thoroughly to reset.

   !["Reset world" dialog of a game with several levels: the "Scope" choice with "Everything", "World only" and "Players only" highlighted (1) above the switches "Create a backup first" and "Start the server again afterwards"](images/07-welt-zuruecksetzen.en.webp)

3. **Confirm**\
   Click **Reset** or **Stop, reset and start**.

> [!CAUTION]
> Resetting loses the buildings, inventories and progress of all players in this world. Without a backup, it cannot be brought back. It is best to tell your players beforehand.

## Use the game's restore points

Some games automatically create their own backups of their world when saving. You find these restore points below the table in the **Restore points** section, on a phone in the world's menu (**…**) under **Bring back a … backup**.

1. **Pick a state**\
   In the **Restore points** section, find the state you want to go back to.

2. **Restore**\
   Click **Restore** in the row's menu. For games with only one world the action is called **Take over**.

   !["Restore points" section below the world table with three automatic backups of the world "Dedicated" from today and the open menu of the newest backup with the "Restore" entry highlighted](images/08-wiederherstellungspunkte.en.webp)

3. **Confirm**\
   The **Restore an earlier state** dialog shows which state is restored. Everything that happened in the world since then is lost.

Restore points only cover the world. You back up the whole server including mods and settings under **Backups**, see [Create Backup](/tutorials/gameserver/create-backup).

## Delete a world

1. **Choose delete**\
   In the world's menu (**…**), select **Delete**. The **Delete world** dialog opens and shows how much storage is freed.

2. **Type the name**\
   Type the world's name into the field to confirm.

3. **Delete for good**\
   Click **Delete world** or the button that names the process, e.g. **Stop, delete and start**.

You cannot delete your standard world or the world that is running right now. The entry is then greyed out and names the reason. Set another world as standard first, or switch to it. The backups the game created for the deleted world are deleted with it.

## Games with exactly one world

If your game has exactly one world per server, the page shows a card with your world instead of a table, with its size, the time of the last save and its **Location**. There you find the buttons **Download**, **Replace** and **Reset**. With **Replace** you upload your own world, which replaces the current one. The steps are the same as for uploading above.

!["World" card of a game with exactly one world: size, last save, the "Location" highlighted (1) and the buttons "Download", "Replace" and "Reset" highlighted (2)](images/09-eine-welt-karte.en.webp)

You manage who plays on your world in [Manage players](/tutorials/gameserver/manage-players). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
