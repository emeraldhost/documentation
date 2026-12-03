---
slug: "delete-world"
language: "en"
title: "How to Delete a World on a Minecraft Java Edition Server"
description: "Delete a world on a Minecraft Java Edition server"
tags: []
date: "2025-09-09"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Delete World"
sort: 10
related: ["gameserver/minecraft/upload-world", "gameserver/minecraft/change-world-seed", "gameserver/minecraft/create-backup", "gameserver/minecraft/disable-nether"]
---

The **Worlds** page in your server's dashboard lists all worlds on your server. Via the menu (…) in the row of a world you can choose **Switch now**, **Rename**, **Download**, **Reset** and **Delete**. There you can also create a new world.

> [!CAUTION]
> If you delete or reset the world, it cannot be restored. Create a [backup](/tutorials/gameserver/create-backup) beforehand in case you need the world again later.

## Reset the world

If you want to start over with a fresh world under the same name, reset the world. It is deleted and Minecraft creates a new world with the seed from `server.properties` on the next start. This applies to your standard world. If you reset another world, it is deleted and only created again once you set it as standard.

1. **Open Worlds**\
   Open your server's dashboard and click **Worlds** in the left sidebar.

2. **Choose Reset**\
   Open the menu (…) in the row of the world and choose **Reset**. The **Reset world** dialog opens. It shows a summary of the world that is deleted and its size.

   !["Worlds" page with the menu of the world world open, the "Reset" entry is highlighted](images/01-welten-menue.en.webp)

3. **Create a backup first**\
   Leave **Create a backup first** enabled. Your whole server is then saved before the world is reset. The backup takes one of your backup slots. If no backup is possible right now, for example because all backup slots are taken, the switch is disabled and the dialog tells you why.

4. **Start the server afterwards**\
   If your server is running, leave **Start the server again afterwards** enabled if it should start right after the reset. If it is stopped and you reset your standard world, enable **Start the server afterwards** instead if it should start right after.

5. **Reset the world**\
   Click **Stop, reset and start**. If you turned **Start the server again afterwards** off, the button is called **Stop and reset**. If your server is stopped, it is called **Reset**, or **Reset and start** with **Start the server afterwards**. A running server is stopped first, a backup is created if the backup switch is on, and then the world is deleted. When the server then starts with your standard world, Minecraft creates the new world and loads it.

   !["Reset world" dialog for world with the switches "Create a backup first" (1) and "Start the server again afterwards" (2) and the "Stop, reset and start" button (3)](images/02-welt-zuruecksetzen.en.webp)

> [!WARNING]
> Everything in this world is lost: buildings, inventories and the progress of all players. Without a backup it cannot be brought back.

> [!TIP]
> Want a different world with a new seed? Change the seed first, see [Change the world seed](/tutorials/gameserver/minecraft/change-world-seed), and then reset the world.

## Create a new world

If you want to keep the old world, create a new world instead. The old world is kept until you delete it.

1. **Open Worlds**\
   Select **Worlds** in the sidebar.

2. **Start a new world**\
   Click **New world**. The **Create new world** dialog opens. Minecraft creates the world itself on start, you only give it a name.

3. **Enter a name**\
   Enter a name under **Name**. Letters, digits, `_` and `-` are allowed, with a maximum of 32 characters. The endings `_nether` and `_the_end` are reserved for the Nether and the End. The name becomes the folder name of the world.

4. **Set a seed (optional)**\
   Enter a seed under **Seed** if you want to generate a specific world. It is written as `level-seed` into `server.properties`. You can find more options via **More options in the config editor**.

5. **Set as standard**\
   **Set as standard afterwards** is already enabled. If your server is running, it is stopped, the new world is set as standard and the server is started again. Minecraft creates the world on that start. If your server is stopped, Minecraft creates the world on the next start and loads it from then on. If you turn the switch off, your previous standard world stays standard. If your server is running, it is stopped, started once with the new world so it is created, and then started again with the standard world. If it is stopped, it is started once so the world is created and then stopped again.

6. **Create the world**\
   If your server is running and **Set as standard afterwards** is enabled, click **Create and restart**, otherwise **Create world**. The new world then appears on the **Worlds** page.

   !["Create new world" dialog with the name world-2 (1), the "Set as standard afterwards" switch turned on (2) and the "Create and restart" button (3)](images/03-neue-welt-anlegen.en.webp)

## Delete a world via the Worlds page

1. **Open Worlds**\
   Select **Worlds** in the sidebar.

2. **Choose Delete**\
   Open the menu (…) in the row of the world you want to remove and choose **Delete**.

3. **Create a backup first**\
   The **Delete world** dialog opens. Leave **Create a backup first** enabled so your whole server is saved first. If no backup is possible right now, for example because all backup slots are taken, the switch is disabled and the dialog tells you why.

4. **Type the name**\
   To confirm, type the name of the world into the field. Only then can the world be deleted.

5. **Choose the restart**\
   If your server is running, **Start the server again afterwards** decides whether it starts again after the deletion.

6. **Delete the world**\
   Click **Stop, delete and start**. If you turned **Start the server again afterwards** off, the button is called **Stop and delete**. If your server is stopped, it is called **Delete world**.

   !["Delete world" dialog for Testwelt with the "Create a backup first" switch turned on, the field "Type Testwelt to confirm" with the typed name Testwelt (1) and the "Stop, delete and start" button (2)](images/04-welt-loeschen.en.webp)

> [!IMPORTANT]
> You cannot delete your standard world, the world the server currently loads. **Delete** is disabled for it, and the menu then shows the hint "This is your standard world. Set another world as standard first." So set another world as standard first: in the menu (…) of another world with **Switch now** (on a stopped server also **Set as standard**), or with **Set as standard afterwards** when creating a new world. To start over with the standard world, use **Reset** instead.

> [!NOTE]
> The Nether and the End belong to their world and are deleted together with it.

## Alternative: delete the world via SFTP

1. **Stop the server**\
   Stop your Minecraft Java Edition server.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Delete the world folder**\
   In the main folder, locate the folder of the world set in `server.properties` under `level-name` (by default `world`) and delete it. On Paper or Spigot servers, the Nether and the End are stored in separate folders. Also delete `<name>_nether` and `<name>_the_end` there.

4. **Start the server**\
   Start your server again. A new world will then be generated automatically.
