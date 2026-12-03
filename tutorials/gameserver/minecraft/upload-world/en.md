---
slug: "upload-world"
language: "en"
title: "How to Upload a World on a Minecraft Java Edition Server"
description: "Upload a world to a Minecraft Java Edition server"
tags: []
date: "2025-08-18"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Upload World"
sort: 8
related: ["gameserver/minecraft/delete-world", "gameserver/minecraft/create-backup", "gameserver/minecraft/join-server", "gameserver/minecraft/addons/link-java-with-bedrock"]
---

The easiest way to upload a world is the **Worlds** page in your dashboard. If your file is larger than the dialog allows per file, use SFTP instead.

## Prepare the world

A Minecraft world is a folder that contains a `level.dat` file. Only folders with a `level.dat` count as a world.

You can find singleplayer worlds on your PC in the `.minecraft/saves` folder. Each subfolder there is a separate world.

## Upload the world via the Worlds page

1. **Pack the world**\
   On your PC, pack the world folder with the `level.dat` as `.zip` or `.tar.gz`.

2. **Open Worlds**\
   Open your server's dashboard and click **Worlds** in the left sidebar. It lists all worlds on your server.

3. **Start the upload**\
   Click **Upload**. The **Upload world** dialog opens. Existing worlds are kept until you decide otherwise.

4. **Select the file**\
   Click **Choose file** or drop the file into the dialog. Below the selection, the dialog shows the largest allowed file size as "Up to … per file". If your server is running, the dialog also shows the **Start the server again afterwards** switch. It applies if the server has to be stopped for the takeover, e.g. when you replace a world. Confirm with **Upload** and keep the window open until the upload is done.

   !["Upload world" dialog with the drop area, the allowed formats .zip and .tar.gz and the limit per file, the "Choose file" button is highlighted](images/01-welt-hochladen.en.webp)

5. **Wait for the takeover**\
   The dialog then closes. In the table you see how the world is unpacked, its structure is checked and it is taken over. When everything is done, the **World uploaded** dialog opens.

6. **Load the new world**\
   On start, the server always loads the standard world. This is how you make the uploaded world the standard world:

   - **Server stopped:** In the **World uploaded** dialog, turn on **Set as standard now** and click **Done**. On the next start, the server loads the new world.
   - **Server running:** Click **Done**. On the **Worlds** page, open the menu (…) in the row of the new world and choose **Switch now**. The **Switch to …** dialog opens. Confirm with **Stop, switch and start**. The server is stopped, switches to the new world and starts again, and connected players are disconnected briefly.

   !["Worlds" page with the menu of the uploaded world survival-2024 open, the "Switch now" entry is highlighted](images/02-jetzt-wechseln.en.webp)

   You also switch worlds later through this menu: **Set as standard** (on a stopped server, applies from the next start) or **Switch now**.

> [!NOTE]
> The Nether and the End belong to the world. They are renamed, downloaded and deleted together with it.

## If the name exists already

If your server already has a world with the name of the uploaded world, a dialog opens after the check whose title ends in **exists already**, e.g. **world exists already**. There you choose how the uploaded world is taken over:

- **Replace**\
  The existing world is replaced with the uploaded one. The **Create a backup first** switch is already on and takes one backup slot. Confirm with **Create backup and replace**. If all backup slots are taken, you lack the backups permission in the team or no further backup is possible right now, the switch is off and cannot be turned on. Without a backup the button reads **Replace**, and the current world cannot be brought back. If the server is running, it is stopped briefly for this. If **Start the server again afterwards** was on in the **Upload world** dialog, it starts again afterwards, otherwise it stays off.
- **New name**\
  Both worlds stay. A free name is already filled in under **Name of the new world**, and you can change it. Confirm with **Take over as …**, e.g. **Take over as world-2**.

If you cancel the dialog, the upload is dropped.

If Minecraft does not allow the name of the uploaded world, the dialog title ends in **does not work as a name**. Then give the world another name under **Name of the new world**.

## If the structure does not fit

If the check finds no folder with a `level.dat` in your file, the **Structure does not fit** dialog opens. Under **Expected** you see what is missing, and below it what was found in your file. Nothing changed on your server, and the uploaded file is deleted again.

Pack the world folder from `.minecraft/saves` again and click **Choose another file** to try again.

## Rename the uploaded world

If your uploaded world has an unwanted name, you can rename it on the **Worlds** page.

1. **Choose Rename**\
   Open the menu (…) in the row of the world and choose **Rename**. The **Rename world** dialog opens.

2. **Enter a new name**\
   Enter the name under **New name**. Letters, digits, `_` and `-` are allowed, with a maximum of 32 characters.

3. **Start the server afterwards**\
   Leave **Start the server again afterwards** enabled. The server is stopped briefly for the rename and started again afterwards.

4. **Rename the world**\
   Click **Stop, rename and start**. The server is stopped, the world is renamed and the server is started again.

   !["Rename world" dialog for survival-2024 with the new name survival (1), the "Start the server again afterwards" switch (2) and the "Stop, rename and start" button (3)](images/03-welt-umbenennen.en.webp)

> [!TIP]
> If you rename your standard world, the new name is also written as `level-name` into `server.properties`, so the server keeps loading it.

## Alternative: upload the world via SFTP

If your file is larger than the dialog allows, it shows the hint **Upload larger worlds via SFTP** after you select it. Via SFTP there is no limit per file. Under **Folder on the server** you see where the world belongs, and **Show SFTP credentials** takes you to your credentials.

> [!CAUTION]
> Via SFTP, the world must not be an archive such as `.zip`. Unzip the world first.

1. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

2. **Upload the world folder**\
   Upload the unpacked world folder with the `level.dat` into the folder the dialog shows under **Folder on the server**.

3. **Load the world**\
   The world then shows up on the **Worlds** page. Make it the standard world through the menu (…) as described above, with **Set as standard** or **Switch now**.

> [!TIP]
> You can also run several worlds in parallel on your server, e.g. with plugins such as [Multiverse-Core](https://modrinth.com/plugin/multiverse-core).
