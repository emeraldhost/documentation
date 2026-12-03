---
slug: "change-world-seed"
language: "en"
title: "How to Change the World Seed on a Minecraft Java Edition Server"
description: "Set the seed in the config editor and create a new world or reset the current world"
tags: []
date: "2025-06-27"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change World Seed"
sort: 11
related: ["gameserver/manage-worlds", "gameserver/use-config-editor", "gameserver/minecraft/create-backup", "gameserver/minecraft/delete-world"]
---

The **Seed** decides how Minecraft generates the landscape of a world. It only applies to new worlds: an existing world stays as it is. For your new seed to take effect, you therefore create a new world on the **Worlds** page or reset the current world.

## Set the seed in the config editor

In the **Config Editor** you set the seed the server uses for its next new world. The current world does not change.

1. **Open the config editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Enter the seed**\
   Find the field **Seed** in the **World** section. It carries the badge **New world required**. Enter the seed you want there. If you leave the field empty, it shows **Random** and the server generates a random seed.

   ![Config editor, search "Seed", "World" card: the "Seed" field with the "New world required" badge and the value -4172144997902289642 is highlighted](images/01-seed.en.webp)

3. **Save**\
   Click **Review and save**. If your server is running, the dialog **Save changes** opens. Under **When saving**, choose **Restart** or **Keep stopped** and confirm.

The value is stored as `level-seed` in the file `server.properties`. It only takes effect once you create a new world or reset the current world as described below.

## Create a new world with the seed

This creates an additional world with your seed. Your previous world stays on the server, and you can switch back to it later.

1. **Open Worlds**\
   Click **Worlds** in the left sidebar of your server's dashboard.

2. **Open the dialog**\
   Click **New world** at the top. The dialog **Create new world** opens.

3. **Enter a name**\
   Enter a name for the world under **Name**. The dialog shows you which characters are allowed and checks right away whether the name is free.

4. **Enter the seed**\
   Enter the seed you want in the field **Seed**. The dialog writes it as `level-seed` to `server.properties`, which overwrites a value from the **Config Editor**. If you leave the field empty, the seed already in `server.properties` stays unchanged.

5. **Set it as standard**\
   Leave **Set as standard afterwards** switched on so the server loads the new world. If your server is running, the dashboard stops it, sets the new world as standard and starts it again. Your players are disconnected briefly.

6. **Create**\
   Click **Create world**. If your server is running, the button reads **Create and restart**.

   !["Create new world" dialog with the name world-2 (1), the seed -4172144997902289642 (2) and the "Set as standard afterwards" switch turned on (3)](images/02-neue-welt-anlegen.en.webp)

Minecraft generates the new world with your seed when the server starts. If your server is stopped, the table shows under the world's name until then that it is created on the next start.

## Reset the current world

If you do not want an additional world but want to replace your current world with a new one, you reset it. The world is deleted in the process; the Nether and the End belong to the world and are deleted with it. On the next start Minecraft creates a new world with the seed from `server.properties`. So enter the seed you want in the **Config Editor** first.

> [!CAUTION]
> Resetting loses the buildings, inventories and the progress of all players in this world. Without a backup it cannot be brought back. It is best to tell your players beforehand.

1. **Open Worlds**\
   Click **Worlds** in the left sidebar of your server's dashboard.

2. **Choose Reset**\
   In the row of your world with the status **Active**, click the menu (**…**) and choose **Reset**. The dialog **Reset world** opens. Under **Deleted** you see which folders are removed.

3. **Keep the backup**\
   Leave **Create a backup first** switched on. The dashboard then saves the whole server into a free backup slot before it deletes the world. If a backup is not possible right now, e.g. because all backup slots are taken, the switch cannot be turned on and the dialog tells you why. Delete an old backup under **Backups** first if you want a backup before the reset.

4. **Choose the restart**\
   If your server is running, **Start the server again afterwards** starts it automatically after the reset. If it is stopped, you can have it started right away with **Start the server afterwards**.

5. **Confirm**\
   Click the button that names the process, e.g. **Stop, reset and start** or **Reset**.

   !["Reset world" dialog for world with the "Deleted" list (1), the "Create a backup first" switch (2) and the "Stop, reset and start" button (3)](images/03-welt-zuruecksetzen.en.webp)

## Without the Worlds page

If the entry **Worlds** is missing in your sidebar, e.g. because you lack the right permission in the team, you can also delete the world by hand.

> [!CAUTION]
> A deleted world folder cannot be restored without a backup. Create a [backup](/tutorials/gameserver/minecraft/create-backup) first.

1. **Enter the seed**\
   Enter the seed in the **Config Editor** as described above and choose **Keep stopped** when saving. If your server is already stopped, the **Config Editor** saves directly.

2. **Delete the world folder**\
   Open the **File Manager** in the left sidebar or connect via [SFTP](/tutorials/gameserver/establish-sftp-connection). Delete the folder of your world in the main directory. Its name is shown in the **Config Editor** in the **World** section under **World name**, by default `world`. If there are folders next to it ending in `_nether` and `_the_end`, delete them as well.

   ![File browser in the root folder, the folders world, world_nether and world_the_end are highlighted](images/04-weltordner.en.webp)

3. **Start the server**\
   Start your server. It creates a new world with your seed.

> [!TIP]
> You find everything the world manager can do under [Manage worlds and saves](/tutorials/gameserver/manage-worlds). If something does not work, open a support ticket in the dashboard.
