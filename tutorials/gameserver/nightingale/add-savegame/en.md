---
slug: "add-savegame"
language: "en"
title: "How to Add a Savegame to Your Nightingale Server"
description: "Add a savegame to a Nightingale server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["nightingale"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Savegame"
sort: 2
related: ["gameserver/nightingale/add-admin", "gameserver/nightingale/create-backup", "gameserver/nightingale/download-savegame", "gameserver/nightingale/join-server"]
---

Nightingale has **no world or save name**. The server always loads whatever is stored in the `Offline` folder. That folder holds your realms and your characters:

| Directory | Content |
|-----------|---------|
| `/NWX/Saved/Offline/DedicatedServer/Deploy/` | The realms, meaning all worlds including their buildings |
| `/NWX/Saved/Offline/<PlatformID>/Profiles/` | The character data of a player. `<PlatformID>` is the Steam or Epic ID of that player. |

> [!TIP]
> Create a [backup](/tutorials/gameserver/nightingale/create-backup) of your current server save before transferring anything, in case you want to switch back later.

## Option 1: Transfer directly from the game

This is the official and easiest way. The very first time you join a still empty server, your client automatically uploads your character **and all realms belonging to it**.

1. **Prepare the server**\
   The server has to be empty, meaning it must not contain a save yet. If a save already exists, reset it first as described further below.

2. **Start the server**\
   Start your server via the dashboard and wait until it is fully up.

3. **Join with the character you want**\
   Be the first to connect, using exactly the character whose progress you want to transfer. How to join your server is described in [Join Server](/tutorials/gameserver/nightingale/join-server).

4. **Wait for the transfer**\
   Character and realms are uploaded while you join. Depending on the size of your worlds this can take a moment.

> [!IMPORTANT]
> The first character to connect determines the content of the server. If you do **not** want a save to be uploaded, connect with a **newly created character** first.

## Option 2: Upload the save via SFTP

Use this route for a save that already comes from a Nightingale server – for example from a [backup](/tutorials/gameserver/nightingale/create-backup) or from another server.

> [!WARNING]
> For a save from your own PC, use **Option 1**. A server stores its realms in the `DedicatedServer/Deploy` subfolder – a local save from your client is structured differently and cannot simply be copied into that directory.

1. **Stop the server**\
   Stop your server via the dashboard. While the server is running it writes to the save files itself.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open the directory**\
   Switch to the following directory:

   ```text
   /NWX/Saved/
   ```

   > [!NOTE]
   > If the folder does not exist yet, start the server once so the folder structure is created. Then stop it again before uploading your files.

4. **Remove the current save**\
   Delete the existing `Offline` folder on the server so the old and the new save do not get mixed up.

5. **Upload the folder**\
   Upload the complete `Offline` folder including all subfolders into the `/NWX/Saved/` directory.

6. **Start the server**\
   Start your server. On startup it now loads the save you uploaded.

> [!WARNING]
> Always upload realms and characters together. If the `Profiles` folder of the matching player is missing, the character belonging to those worlds is missing too.

> [!TIP]
> Without SFTP, open **Worlds** in the dashboard: pack the `Offline` folder into a `.zip` or `.tar.gz` archive and upload it there with **Replace** (or with **Upload** if there is no save on the server yet).

## Reset the save

If you want to start over on your server, delete the stored state completely:

1. **Create a backup**\
   Create a [backup](/tutorials/gameserver/nightingale/create-backup) first. This step cannot be undone.

2. **Stop the server**\
   Stop your server via the dashboard.

3. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

4. **Delete the folders**\
   Delete the following two folders completely:

   ```text
   /NWX/Saved/Offline/
   /NWX/Saved/Config/
   ```

5. **Start the server**\
   Start your server. It recreates the folders on startup and is empty again.

> [!WARNING]
> Deleting `/NWX/Saved/Config/` also removes the server state – including the list of banned players. After the reset all bans are lifted.

## Difficulty of the first world

> [!NOTE]
> You set the starting difficulty in the **dashboard** in the **Config Editor** in the **Starting map difficulty** field (**Easy**, **Medium**, **Hard** or **Extreme**, the default is **Easy**). It only affects the **very first world** the server creates itself – so only if no character with its own realms is imported. Existing realms remain unchanged.
