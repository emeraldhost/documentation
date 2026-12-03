---
slug: "change-gamemode"
language: "en"
title: "How to Change the Game Mode on Your Minecraft Java Edition Server"
description: "Change a player's game mode and set the default game mode for new players in the dashboard or by command"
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
short_title: "Change Game Mode"
sort: 21
related: ["gameserver/minecraft/manage-players", "gameserver/minecraft/grant-op-rights", "gameserver/use-config-editor", "gameserver/use-console"]
---

You change the **game mode** of a single player directly on their detail page under **Players**. Which game mode new players start in is set in the **Config Editor**. You can also change a player's game mode by command in the console or in the in-game chat.

## Change a player's game mode

In the dashboard this only works while your server is running and the player is currently playing on it.

1. **Open Players**\
   Open your server's dashboard and click **Players** in the left sidebar.

2. **Open the detail page**\
   Click the player's name in the list, or click **Details** in the row's menu.

3. **Choose a game mode**\
   Under **Game mode**, choose **Survival**, **Creative**, **Adventure** or **Spectator**. We send the command to the console right away, then "Game mode … sent" appears.

   ![Profile card on the detail page of the player: the "Game mode" selection with Survival, Creative, Adventure and Spectator is highlighted, Survival is selected](images/01-spielmodus-spieler.en.webp)

> [!NOTE]
> The highlighted mode is the state of the last save of the player file. If the player has switched modes in the game since then, you only see it after the next save.

If the game mode is greyed out, the hint below it tells you why:

| Hint | What you can do |
| --- | --- |
| "Only works while your server is running." | Start your server. |
| "Only works while … is playing on the server." | Wait until the player is online. |
| "You do not have the right to manage players." | Ask your team for the **Manage Players** right. |

The detail page only offers **Spectator** from Minecraft 1.8 on.

## Set the default game mode for new players

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Choose a game mode**\
   In the **Gameplay** section, choose the mode you want under **Game mode**. New players start in this mode. The default is **Survival**.

3. **Force the game mode (optional)**\
   Turn on **Force game mode** if every player should be put into this game mode when joining, including players who have been on your server before.

   ![Config editor, search "Game mode", "Gameplay" card: the fields "Game mode" set to Survival (1) and "Force game mode" (2) are highlighted](images/02-standard-spielmodus.en.webp)

4. **Save**\
   Click **Review and save**. If your server is stopped, we save right away. If it is running, choose in the **Save changes** dialog whether we **Restart** it afterwards or **Keep stopped**.

> [!IMPORTANT]
> Both settings are stored in the file `server.properties`, which your server only reads on start. If your server is running, we stop it to save. Anyone playing at that moment loses the connection.

## Change the game mode by command

You can use the `gamemode` command in your server's console or in the in-game chat. Use these values:

| Game mode in the dashboard | Value in the command |
| --- | --- |
| **Survival** | `survival` |
| **Creative** | `creative` |
| **Adventure** | `adventure` |
| **Spectator** | `spectator` |

### In the console

1. **Open the console**\
   Open your server's dashboard and click **Console** in the left sidebar. Alternatively, use the **Live Console** card on the **Overview**.

2. **Send the command**\
   Type the command without a slash (/) into the **Enter a command...** field and replace `<player-name>` with the player's name:

   ```text
   gamemode creative <player-name>
   ```

   !["Live Console" card with the start lines of the server, the input with the command gamemode creative Luca is highlighted](images/03-konsole-gamemode.en.webp)

### In the in-game chat

In the game you need operator rights of level 2 or higher. How to grant them is explained in [Grant OP rights](/tutorials/gameserver/minecraft/grant-op-rights).

1. **Open the chat**\
   Open the chat in Minecraft, by default with the `T` key.

2. **Enter the command**\
   Enter the command with a slash and press Enter:

   ```text
   /gamemode creative <player-name>
   ```

> [!TIP]
> On the **Players** page you also manage the allowlist, operators and bans. Find out more in [Manage players](/tutorials/gameserver/minecraft/manage-players).

If something does not work, open a support ticket in the dashboard.
