---
slug: "moderate-server"
language: "en"
title: "Moderate Your Minecraft Java Edition Server"
description: "Moderate your Minecraft Java Edition server on the Players page, via the in-game chat or the console"
tags: []
date: "2025-08-09"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Moderate Server"
sort: 19
related: ["gameserver/minecraft/addons/setup-simple-voice-chat", "gameserver/minecraft/addons/setup-squaremap", "gameserver/minecraft/change-gamemode", "gameserver/minecraft/change-weather"]
---

You kick or ban disruptive players on the **Players** page of your server's dashboard, with a command in the in-game chat or through the **Console**.

## Moderate the server in the dashboard

On the **Players** page you kick, ban and unban players without commands.

1. **Open the players page**\
   Open your server's dashboard and click **Players** in the left sidebar.

2. **Choose an action**\
   In the player list, open the menu **…** at the end of the player's row and choose **Kick**, **Ban** or **Unban**. **Kick** only works while your server is running and the player is online. You find banned players in the **Banned** tab.

   ![Player list with the menu of Jonas open, the "Kick" and "Ban" entries are highlighted](images/01-spieler-menue.en.webp)

3. **Confirm**\
   Confirm in the dialog with **Kick**, with **Ban** (depending on the chosen duration **Ban permanently** or **Ban for … days**) or with **Lift ban**. If the player is online, the ban disconnects them at once. **Unban** does not lift an IP ban; use `pardon-ip` for that.

   ![Dialog for banning Jonas with the duration choice, the "Ban permanently" button is highlighted](images/02-bannen.en.webp)

You find the details in [Kick and ban players](/tutorials/gameserver/minecraft/kick-ban-players) and [Manage players](/tutorials/gameserver/minecraft/manage-players).

## Moderate the server via the in-game chat

> [!WARNING]
> Make sure you have the permissions required to run the command. You can find a guide on how to grant yourself OP rights here: [Guide](/tutorials/gameserver/minecraft/grant-op-rights)

1. **Open the chat**\
   Open the chat, by default with the `T` key.

2. **Enter a command**\
   Use one of the following moderation commands in the chat:

    ```text
    /ban <player> [<reason>]    # Bans the player from the server
    /ban-ip <player | IP address> [<reason>]    # Bans the player's IP from the server
    /pardon <player>    # Unbans the player from the server
    /pardon-ip <IP address>    # Unbans the player's IP from the server
    /kick <player> [<reason>]    # Kicks the chosen player from the server
    ```

## Moderate the server via the server console

> [!WARNING]
> In the console, all commands must be entered without the leading `/`.

1. **Open the dashboard**\
   Open your server's dashboard.

2. **Open the console**\
   In the left sidebar, click **Console**. You also find the **Live Console** box in your server's **Overview**.

3. **Enter a command**\
   Use one of the following moderation commands in the console:

    ```text
    ban <player> [<reason>]    # Bans the player from the server
    ban-ip <player | IP address> [<reason>]    # Bans the player's IP from the server
    pardon <player>    # Unbans the player from the server
    pardon-ip <IP address>    # Unbans the player's IP from the server
    kick <player> [<reason>]    # Kicks the chosen player from the server
    ```

   !["Live Console" card with the start lines of the server, the input with the command kick Jonas Please reconnect is highlighted](images/03-konsole-kick.en.webp)
