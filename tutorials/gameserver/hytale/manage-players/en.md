---
slug: "manage-players"
language: "en"
title: "How to Manage Players on Your Hytale Server"
description: "Manage whitelist, ban, operator, game mode, life and stamina of your Hytale players right in the dashboard"
tags: []
date: "2026-12-01"
visibility: "public"
cta: "gameserver"
product_keys: ["hytale"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Manage Players"
sort: 7
related: ["gameserver/manage-players", "gameserver/hytale/kick-ban-players", "gameserver/hytale/add-admin", "gameserver/hytale/enable-whitelist"]
---

Every player of your Hytale server has their own **detail page** in the dashboard. There you see name, UUID, life and stamina from the player file and set whitelist, ban and operator with a switch, without typing commands in the console.

## Prerequisites

- Your team role needs the **Manage Players** permission.
- Kick, game mode, life and stamina only work while your server is running.

To learn how to assign permissions, see [Manage Roles and Permissions](/tutorials/general/teams/manage-roles-and-permissions). The player list itself is explained in [Manage Players](/tutorials/gameserver/manage-players).

## Open the detail page

1. **Open the players**\
   Open your server's dashboard and click **Players** in the left sidebar.

2. **Choose details**\
   Click the menu (**…**) on the right of the player's row and then **Details**.

**Players** at the top left takes you back to the list.

## What you see at the top

The head of the page shows the player's name and badges such as **Whitelist**, **Banned** or **Operator**. Another badge shows when Hytale last saved the player file ("Last saved …"), or **No player file**.

Under **UUID** you find the player's UUID with a copy button. If it says **Not known yet**, the dashboard only knows the name. The UUID is in the player file once the player has been on your server.

Depending on your server's state, the page also shows a hint at the top:

| Hint | Meaning |
| --- | --- |
| **Your server is off** | Whitelist, ban and operator are written straight into the files and apply from the next start. Kick, game mode, life and stamina only work while your server runs. |
| **No player file yet** | The file appears once the player has been on your server and Hytale has saved. Until then there are no values and no actions by name. |

## Set whitelist, ban and operator

The **Control** card has three switches:

| Switch | What it does |
| --- | --- |
| **On the whitelist** | Adds the player to the whitelist or removes them. |
| **Banned** | Bans the player permanently or lifts the ban. A banned player can no longer join, not even through the whitelist. |
| **Operator** | Gives the player operator rights or takes them away. |

The card says how your changes arrive:

- While your server runs, it says "Applies at once through the console. We set everything by UUID." Each switch then sends a command to the console.
- While your server is off, it says "Your server is off, we write straight into the files." The change applies from the next start.

The dashboard sets all three by UUID only, because Hytale resolves names by their beginning. If it does not know the UUID yet, the card shows "UUID not known yet" and the switches stay grayed out until the player has been on your server.

### Ban a player

1. **Switch it on**\
   Switch on **Banned**. The ban dialog opens.

2. **Enter a reason (optional)**\
   Under **Reason (optional)** you enter what the player sees on their next connection attempt. The reason can be at most 120 characters long. Allowed are letters, digits, spaces and `. , ! ? _ -`.

3. **Confirm**\
   Click **Ban**.

> [!NOTE]
> **Ban by UUID**\
> If your server is not logged in with Hytale, the ban by UUID only takes effect when you enter it while the server is stopped. In that case, stop your server before banning.

You lift the ban by switching **Banned** off again.

## Kick a player and change the game mode

The head of the page has the **Kick** button and the **Game mode** selection with **Adventure** and **Creative**. Both only work while your server runs and the dashboard knows the player's full name from their player file.

1. **Choose the action**\
   Click **Kick** or choose the new mode under **Game mode**.

2. **Confirm online**\
   Tick **The player must be online** in the dialog. Without it, the action cannot be confirmed.

3. **Confirm**\
   Click **Kick** or **Change**.

A kick disconnects the player from the server, they can rejoin right away. For longer, only a ban helps.

> [!WARNING]
> On Hytale the dashboard does not see who is online. The commands go to the console with the name. If the player is not online, the command hits another player whose name starts the same.

## Life and stamina

The **Status** card shows **Life** and **Stamina** as bars. The values come from the player file in the `universe/players` folder. Hytale saves the file regularly and when the player leaves. The dashboard does not see live values.

Next to the bars you find these buttons:

| Button | What it does |
| --- | --- |
| **Kill** | The player dies at once and respawns at the spawn point. |
| **Heal** | Sets life to the maximum. |
| **Empty** | Sets stamina to zero. |
| **Fill** | Sets stamina to the maximum. |

Here too you confirm **The player must be online** in the dialog. The buttons only work while your server runs. If there is no player file for the player yet, the card shows **No player file** and there are no values.

How to kick and ban players through the console is explained in [Kick & Ban Players](/tutorials/gameserver/hytale/kick-ban-players). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
