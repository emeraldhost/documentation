---
slug: "change-weather"
language: "en"
title: "Change the Weather on Your Minecraft Java Edition Server"
description: "Step-by-step instructions on how to change the weather on your Minecraft Java Edition server using the in-game chat or the server console"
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
short_title: "Change Weather"
sort: 26
related: ["gameserver/minecraft/addons/setup-simple-voice-chat", "gameserver/minecraft/addons/setup-squaremap", "gameserver/minecraft/change-gamemode", "gameserver/minecraft/moderate-server"]
---

> [!WARNING]
> Make sure you have the necessary rights to execute the command! Here you can find instructions on how to give yourself OP rights: [Instructions](/tutorials/gameserver/minecraft/grant-op-rights)

## Weather commands

| Command | Effect |
| --- | --- |
| `weather clear` | clear sky |
| `weather rain` | rain |
| `weather thunder` | thunderstorm |

## Change the weather via the in-game chat

1. **Open the chat**\
   Open the chat. By default with the `t` key.

2. **Enter the command**\
   Enter one of the weather commands with a `/` in front, e.g.:

   ```text
   /weather clear
   ```

## Change the weather via the server console

> [!WARNING]
> In the console, all commands must be entered without `/`! The slash icon in front of the console input field reminds you of this as well.

> [!NOTE]
> To use the console, you need the **Console: Send Commands** permission in your team. Without it, the **Live Console** box shows the hint "No access to the console".

1. **Open the dashboard**\
   Open your Minecraft Java Edition server's dashboard.

2. **Open the console**\
   Click **Console** in the left sidebar or use the **Live Console** box in your server's **Overview**. Learn more in [Use Console](/tutorials/gameserver/use-console).

3. **Enter the command**\
   Enter one of the weather commands without `/`, e.g.:

   ```text
   weather clear
   ```

   !["Live Console" card with the start lines of the server, the input with the command weather clear is highlighted](images/01-konsole-weather.en.webp)
