---
slug: "manage-players"
language: "en"
title: "How to Manage the Players on Your Game Server"
description: "See who is online, add players to lists, kick, ban and send messages, right in your game server's dashboard"
tags: []
date: "2026-12-01"
visibility: "public"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Manage Players"
sort: 13
related: ["gameserver/minecraft/manage-players", "gameserver/steamid64-find-out", "gameserver/manage-worlds", "gameserver/use-console"]
---

On the **Players** page you see who is currently playing on your game server and manage your game's lists, for example admins, bans or an allowlist. You can kick and ban players and send everyone a message without typing commands in the console.

## Which games have the page

We set up player management for each game individually. Whether it exists for your game, you can tell by the **Players** entry in the left sidebar of your server's dashboard. If it is missing, player management is not available for your game yet or you lack the right permission.

How much the page can do depends on the game:

- For some games you only see who is online, or even only how many players are online, because the game does not report names.
- For others you also edit the game's lists, e.g. admins, bans or an allowlist. An allowlist (often called whitelist in the past) decides who may join at all.
- For Minecraft Java Edition and Hytale there is also a detail page per player with further actions.

The page always shows you only what your game supports. Many games also have their own guides, e.g. [Manage players on Minecraft](/tutorials/gameserver/minecraft/manage-players) or the guides on kicking, banning and adding admins in your game's category, such as [Kick and ban players on Valheim](/tutorials/gameserver/valheim/kick-ban-players).

## Prerequisites

- You need the team permission **Manage Players**. Without it, you do not see the entry in the sidebar. You still see the number of players online in the header.
- Kicking, messages and some changes only work while your server is running.
- If your server has expired, the dashboard sends you back to the **Overview**.

To learn how to assign permissions, see [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).

## Open the page

Open your server's dashboard and click **Players** in the left sidebar. Alternatively, click the **View All Players** icon in the header.

At the top, depending on the game, you find the buttons **Add player**, **Message everyone** and **Kick player** as well as cards with numbers, e.g. **Online now**. Below them are the tabs:

| Tab | Content |
| --- | --- |
| **Online** | Who is playing on your server right now. |
| Your game's lists | e.g. admins, bans or allowlist, depending on the game. |
| **All known players** | Everyone who has been on your server before. |

Use the search field to find a specific player. Each row has a menu (**…**) on the right with the actions for that player. What does not work right now stays greyed out and names the reason, e.g. "Only works while your server is running."

!["Players" page of a Minecraft server with the "Message everyone" and "Add player" buttons (1), the tabs "Online", "Allowlist", "Operators", "Banned" and "All known players" (2) and the menu (…) in Luca's row (3)](images/01-spielerseite.en.webp)

> [!NOTE]
> If the players online show **Not available**, the server query is not answering. The dashboard then cannot see who is playing. You can still edit the lists.

## When changes take effect

Depending on the game and your server's state, the page shows a hint at the top about how your changes arrive:

| Hint | Meaning |
| --- | --- |
| **Changes take effect right away** | Every change is sent to the console as a command. |
| **Your server is off** | Changes are written directly into the game's files and apply from the next start. |
| **Changes take effect with the next restart** | The game only reads its lists on start. **Restart server** applies them right away. |
| **Editing only works on a stopped server** | The game rewrites its lists when it shuts down and would overwrite your changes. Click **Stop server** first. |
| **You manage players in …** | Your game has its own web panel switched on, e.g. txAdmin. You then set bans and admins there. |

### Games with their own web panel

Some games come with their own web panel, currently txAdmin for FiveM. When it is switched on, the page shows the hint "You manage players in txAdmin" at the top with the **Open txAdmin** button below it, which opens the panel in a new tab. The page then hides its lists. You still see who is online here. As long as the panel's setup is still open, it also says where to find the PIN for the first login, with the **Go to console** link.

!["Players" page of a FiveM server with the "You manage players in txAdmin" notice and the "Open txAdmin" button highlighted](images/02-txadmin-hinweis.en.webp)

How to switch on and set up txAdmin is explained in [Enable txAdmin](/tutorials/gameserver/fivem/enable-txadmin). Hytale has its own detail page per player, see [Manage Players on Hytale](/tutorials/gameserver/hytale/manage-players).

## Add a player

This is how you add a player to a list, e.g. as an admin or to the allowlist.

1. **Open the dialog**\
   Click **Add player** at the top.

2. **Enter the player**\
   Enter the player's name, ID or profile link in the **Player ID** field. For Minecraft Java Edition the field is called **Minecraft name**, for Minecraft Bedrock Edition **Gamertag**. The dialog tells you which details your game understands. The dashboard recognizes the kind of input by itself. You find help under **Where do I find the ID?**.

3. **Choose the list**\
   Under **Where to?**, choose which list the player goes into. Each list shows a short line on what it does.

4. **Add**\
   Click **Add** or the button that names the list.

   !["Add player" dialog with "Finn" in the "Minecraft name" field (1), the "Allowlist" list chosen under "Where to?" (2) and the "Add to the Allowlist" button (3)](images/03-spieler-hinzufuegen.en.webp)

Many games recognize players by their SteamID64 or Epic Games ID. To find them, see [Find out your SteamID64](/tutorials/gameserver/steamid64-find-out) and [Find out your Epic Games ID](/tutorials/gameserver/epicgamesid-find-out).

> [!WARNING]
> Once you switch an allowlist on, only listed players get onto your server, not even you if you are missing. If it is on but empty, the page warns you with "Nobody can join like this, not even you." Add yourself first.

## Switch the allowlist on or off

If your game has an allowlist, its card has a switch with the list's name, e.g. "Allowlist on". If it is on, it says "Listed players only" below it, if it is off, "Everyone can join".

## Kick a player

A kick disconnects the player from the server. They can join again right away. For longer, only a ban helps.

1. **Choose kick**\
   Click **Kick** in the player's menu (**…**) or **Kick player** at the top.

   ![Open menu (…) of the player Luca with the "Kick" entry highlighted](images/04-menue-kicken.en.webp)

2. **Enter a reason (optional)**\
   The player sees the **Reason** when disconnected.

3. **Confirm**\
   Click **Kick**.

Kicking only works while your server is running.

## Ban and unban a player

1. **Choose ban**\
   Click **Ban** in the player's menu (**…**).

2. **Enter a reason (optional)**\
   The player sees the **Reason** when trying to join. It can be at most 120 characters long.

3. **Choose a duration (if offered)**\
   If the dialog offers a **Duration**, choose there whether the ban is permanent or ends after a number of days. If your game has no timed bans itself, e.g. Minecraft, the dashboard lifts the ban automatically when it ends.

4. **Check further options**\
   If the player is online right now, the ban disconnects them immediately. For some games you can also block their IP address with **Ban the IP address too**. Then other accounts from the same connection cannot get onto the server either.

   !["Ban Jonas" dialog with "Griefing" in the "Reason" field (1), the chosen duration "7 days" (2), the "Ban the IP address too" switch (3) and the "Ban for 7 days" button](images/05-spieler-bannen.en.webp)

5. **Confirm**\
   Click **Ban**, **Ban permanently** or, for a timed ban, **Ban for … days**.

You can lift a ban at any time: open the list of bans, click **Unban** in the player's menu (**…**) and then **Lift ban**. If your game has an allowlist that is on, also select "Put back on the Allowlist" in the dialog (the dialog names your game's list), otherwise the player still cannot join.

## Message everyone

1. **Open the dialog**\
   Click **Message everyone** at the top. To write to a single player, use **Send message** in their menu (**…**).

2. **Write the message**\
   Enter your message, e.g. "Restart in 5 minutes". It can be at most 200 characters long and must not start with a slash (/). Letters, digits, spaces and `. , ! ? : - ( )` are allowed.

3. **Send**\
   Click **Send**. All players who are online right now see the message in the chat.

## Further actions depending on the game

Depending on the game, a player's menu (**…**) has more entries:

| Action | What it does |
| --- | --- |
| **Details** | Opens the player's detail page (Minecraft Java Edition and Hytale). |
| **Make op** / **Remove op** | Gives a Minecraft player operator rights or takes them away. |
| **Change op level** | Changes which commands an operator may use in Minecraft. |
| **Change game mode** | Switches the player's game mode while your server is running. |
| Add and remove | Adds the player to one of your game's lists or removes them from it. |

To learn how player management works in detail for Minecraft, see [Manage players on Minecraft](/tutorials/gameserver/minecraft/manage-players). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
