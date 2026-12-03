---
slug: "change-view-distance"
language: "en"
title: "How to Change the View Distance on a Minecraft Java Edition Server"
description: "Change the view distance (view-distance) of a Minecraft Java Edition server in the Config Editor or via SFTP"
tags: []
date: "2025-05-19"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change View Distance"
sort: 28
related: ["gameserver/use-config-editor", "gameserver/minecraft/change-simulation-distance", "gameserver/minecraft/improve-performance", "gameserver/establish-sftp-connection"]
---

The view distance determines how far players see the world of your Minecraft server. In the dashboard, the setting is called **View distance** and you change it in the **Config Editor**, without editing a file by hand.

## What is the view distance?

The `view-distance` determines **how many chunks the server loads and sends to clients**. A chunk in Minecraft is an area of 16x16 blocks. With a view distance of 10, the server sends 10 chunks in each direction around the player's chunk, which is a square of 21x21 chunks.

> [!NOTE]
> **Animals, plants or redstone stand still?**\
> That is not handled by the view distance but by the [simulation distance](/tutorials/gameserver/minecraft/change-simulation-distance) (`simulation-distance`). It sets how far animals, plants and redstone keep running. Do not set it higher than the view distance.

## Effects on the server

- Higher values allow a larger world view.
- Every extra chunk costs noticeable memory.
- The more players are online at the same time, the greater the load on the server.
- Values that are too high can cause stuttering, connection problems or high RAM usage.

## Change the view distance in the Config Editor

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the view distance**\
   On the left under **Settings**, click the **World** category. There you find the **View distance** setting. Alternatively, search for "View distance" in the search field at the top, or in **Expert mode** for the key `view-distance`.

3. **Change the value**\
   Enter the value you want. You can choose from 3 to 32 chunks; the default is `10` ("Default: 10"). The **Unsaved changes** bar appears at the bottom.

   ![Config editor, search "View distance", "World" card: the "View distance" field with the value 12 is highlighted](images/01-sichtweite.en.webp)

4. **Review and save**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens.

5. **Choose how to save**\
   Under **When saving**, choose either **Restart** or **Keep stopped** and confirm with **Stop, save and start** or **Stop and save**. **No restart** is not possible here, because the server overwrites `server.properties` when it stops.

   !["Save changes" dialog with the "View distance" change from 10 to 12 chunks; the choice under "When saving" (1) and the "Stop, save and start" button (2) are highlighted](images/02-aenderungen-speichern.en.webp)

If your server is already stopped, there is no dialog: the change is saved directly and applies on the next start. You can find more about modes, search and saving in [How to use the Config Editor](/tutorials/gameserver/use-config-editor).

## Change the view distance via SFTP

If you prefer to edit the file yourself, you can also do this via SFTP.

> [!WARNING]
> Stop your server before you edit `server.properties`. The server overwrites the file when it stops, so a change made while it is running gets lost.

1. **Stop the server**\
   In your server's dashboard, click **Stop** on the right of the header and confirm. Wait until the server is offline. You can find more in [Overview and power](/tutorials/gameserver/server-overview-and-power).

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection) and open the file `server.properties`.

3. **Change the entry**\
   Look for the `view-distance` entry and change the value, e.g.:

   ```properties
   view-distance=10
   ```

4. **Start the server**\
   Save the file and click **Start** in the header.

## Client-side note

The server's view distance is the **upper limit**: the client cannot see further than the server sends. For players to actually see the full view distance, the render distance in their own game settings also has to be set high enough.

> [!TIP]
> If something does not work, open a support ticket in the dashboard. You can find more tips for a smooth server in [Improve performance](/tutorials/gameserver/minecraft/improve-performance).
