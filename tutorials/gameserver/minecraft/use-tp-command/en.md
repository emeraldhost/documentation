---
slug: "use-tp-command"
language: "en"
title: "How to Use the Teleport Command on Your Minecraft Java Edition Server"
description: "Teleport players on your Minecraft Java Edition server with the teleport command in the chat or the console"
tags: []
date: "2025-06-20"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Use Tp Command"
sort: 20
related: ["gameserver/minecraft/kick-ban-players", "gameserver/minecraft/upload-world", "gameserver/minecraft/addons/link-java-with-bedrock", "gameserver/minecraft/addons/setup-bluemap"]
---

With the `tp` command you teleport yourself or other players to a player or to coordinates. You can enter it in the in-game chat or in the **Console** of your server.

## Use teleport commands in the in-game chat

> [!WARNING]
> Make sure you have the necessary rights to execute the command. How to give yourself OP rights is explained in the guide [Grant OP Rights](/tutorials/gameserver/minecraft/grant-op-rights).

1. **Log in**\
   Log in to your Minecraft server.

2. **Open the chat**\
   Open the chat. By default with the `t` key.

3. **Enter the command**\
   Use one of the following teleport commands in the chat:

   ```text
   /tp <player name> # Teleports you to a player
   /tp <player name> <target player name> # Teleports a player to another player
   /tp <X> <Y> <Z> # Teleports you to a coordinate
   /tp <player name> <X> <Y> <Z> # Teleports a player to a coordinate
   ```

## Use teleport commands in the server console

> [!NOTE]
> In the console, enter commands without the leading `/`, e.g. `tp Luca 100 64 200`.

1. **Open the dashboard**\
   Open your Minecraft Java Edition server's dashboard.

2. **Open the console**\
   Click **Console** in the left sidebar. There you find the **Live Console** box. The same box is also shown in the **Overview** of your server.

3. **Enter the command**\
   Use one of the following teleport commands in the console:

   ```text
   tp <player name> <target player name> # Teleports a player to another player
   tp <player name> <X> <Y> <Z> # Teleports a player to a coordinate
   ```

   !["Live Console" card with the start lines of the server, the input with the command tp Luca 100 64 200 is highlighted](images/01-konsole-tp.en.webp)

> [!TIP]
> You can also send a player back to their spawn point without a command: on the player detail page, click **Teleport to the spawn point** in the **Spawn point** section. This works while your server is running, the player is currently playing on the server and you have the right to manage players. If the spawn point shows **World spawn**, the player file names no spawn point of its own and the button stays disabled. How to open the detail page is explained in the guide [Manage Players](/tutorials/gameserver/minecraft/manage-players).
