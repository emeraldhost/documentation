---
slug: "server-overview-and-power"
language: "en"
title: "How to Use the Overview of Your Game Server and Start or Stop It"
description: "Read the status and address of your game server, start, stop or restart it and change its display name"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Overview and Power"
sort: 1
related: ["gameserver/understand-network-and-ports", "gameserver/use-console", "gameserver/change-subdomain", "gameserver/set-up-scheduled-tasks"]
---

The **Overview** is the start page of your game server's dashboard. Here you see at a glance whether your server is running, which address your players connect with and how long it still runs. From the header you start, stop and restart it.

## Open the overview

Open your server's dashboard. You land in the **Overview** automatically. From any other page, click **Overview** in the left sidebar to get back.

The header with the status, the address and the power buttons sits above every page of the dashboard, not only in the overview.

## Read the status

At the top left of the header, a colored indicator shows which state your server is in:

| Status | Meaning |
| ------ | ------- |
| **Running** | Your server is started, players can connect. |
| **Starting** | Your server is booting up. |
| **Stopping** | Your server is shutting down. |
| **Offline** | Your server is turned off. |
| **Connecting** | The dashboard is still requesting the current state, e.g. right after you open the page. |
| **Maintenance** | Maintenance is running on your server's host system, the physical machine it runs on. |
| **Expired** | Your server's runtime has ended. |
| **Suspended** | Your server has been suspended. Our support team can help you. |

![Header of a running gameserver with the status "Running" (1), the server ID (2) and the server address 169.254.169.254:25565 below the name (3) highlighted](images/01-kopfzeile-status-adresse.en.webp)

Next to it is the **Server ID**, prefixed with `#`. Click it to copy it. The server ID helps our support team find your server quickly.

## Copy the server address

The address your players connect with is shown in the header right below your server's name. Click it to copy it to the clipboard:

- If your server has a subdomain, the subdomain is shown (tooltip **Copy subdomain**). If your game needs a port for it, the port follows after a colon.
- Without a subdomain you see the IP address with the port, e.g. `169.254.169.254:25565` (tooltip **Copy IP address and port**).

The IP address and port are also shown in the **Overview** in the **Server Information** box in the **IP Address** row and at the top of the left sidebar, even if your server has a subdomain.

Right after the installation or after a move, your server sometimes has no address yet. You then see **Resolving address …**. If no address arrives after a while, **No address yet** appears with a **Try again** button.

> [!IMPORTANT]
> When you switch the performance class, when a trial server is taken over, or when we move your server to another host system, the IP address and port change. A subdomain follows automatically. So it is best to give your players the subdomain, see [Change subdomain](/tutorials/gameserver/change-subdomain).

To learn which other ports your server has, see [Understand network and ports](/tutorials/gameserver/understand-network-and-ports).

## Start, stop and restart the server

The buttons are in the header to the right of your server's name, on narrower screens below it. Only the buttons that fit right now are shown: a running server has **Stop** and **Restart**, a server that is off has **Start**.

| Button | What happens |
| ------ | ------------ |
| **Start** | Starts your server right away, without confirmation. |
| **Stop** | Shuts your server down cleanly. All connected players are disconnected. |
| **Restart** | Shuts your server down cleanly and starts it again right away. The server is interrupted briefly. |
| **Force Stop** | Ends your server immediately, without shutting down running processes cleanly. |

To stop your server:

1. **Choose stop**\
   Click **Stop** in the header. The **Confirm Stop** dialog opens.

2. **Confirm**\
   Click **Stop** in the dialog. The status changes to **Stopping** and then to **Offline**.

   !["Confirm stop" dialog with the "Stop" button highlighted](images/02-stoppen-bestaetigen.en.webp)

**Restart** and **Force Stop** work the same way, each with its own confirmation dialog. You also find restart as an icon in the top bar.

> [!TIP]
> If you hold Shift while clicking, the action runs without confirmation.

### If the server does not stop

If your server hangs while shutting down, the **Force Stop** button replaces **Stop** while the status is **Stopping**. You also find it at any time in the **Actions** dropdown.

![Header of a gameserver in the "Stopping" state (1) with the "Force stop" button highlighted (2)](images/05-stoppen-erzwingen.en.webp)

> [!CAUTION]
> **Force Stop** ends your server immediately. Unsaved progress and worlds can be lost. Always try **Stop** first and wait a moment.

### When the buttons are locked

- **Missing permission:** If you are not the owner of the team, your role needs the **Start & Stop** permission. See [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).
- **Expired or suspended:** **Start** is greyed out and a tooltip names the reason. You renew an expired server via **Renew**, see [Renew your server](/tutorials/gameserver/renew-server).
- **Maintenance:** While maintenance is running on the host system, the buttons are locked briefly. The tooltip shows "Maintenance is currently in progress, actions are temporarily unavailable."
- **Running operation:** While the Config Editor is saving or a world management operation is running, **Start** and **Restart** are locked until it is done. **Stop** remains possible.
- **Installation or move:** While your server is being installed, reinstalled, updated, switched to another instance or moved, you see the progress instead of the page, e.g. "Your server is being reinstalled". Afterwards, the buttons are available again.

## Server information

The **Server Information** box in the **Overview** holds the most important details. Which rows appear depends on the game and your server:

| Row | Content |
| --- | ------- |
| **Status** | The same status as in the header. |
| **Class** | Your server's performance class. **More performance?** compares it with the next one, see [Switch performance class](/tutorials/gameserver/change-performance-class). |
| **Uptime** | How long your server has been running since the last start. |
| **Version** | The game version, once your server reports it. On Minecraft you change it here with the pencil icon. |
| **Players** | How many players are online right now, for games with a player query. |
| **IP Address** | IP address and port to connect, copied with a click. |
| **Subdomain** | Your server's subdomain, with icons to edit and remove it. |
| **Location** | Your server's location with its country. |
| **Expires** | When your runtime ends. A click opens the renewal. |

!["Server Information" card of a running gameserver with the status "Running" (1) and the IP address with port (2) highlighted; below it the "Auto-renewal" box with the status "Inactive"](images/03-server-informationen.en.webp)

Below it is the **Auto-renewal** switch. To learn how it works, see [Renew your server](/tutorials/gameserver/renew-server).

If the header shows "Players: not available" instead of the player count, the player count could not be queried right now. Your server can still be running.

## More boxes in the overview

- **Current Instance:** which game is active right now, with **View All Instances**. See [Use instances](/tutorials/gameserver/use-instances).
- **Resource usage:** the current load of the processor, memory and storage compared to your limits. If your server is off, it shows **Server is offline**. If storage runs low, **Your storage is almost full** appears with the **Add storage** button.
- **Online now:** for games that report player names, the players who are connected right now.
- **Live Console:** your server's output in real time. To learn how to send commands, see [Use console](/tutorials/gameserver/use-console).

## Recommendations in the overview

Above the **Live Console**, the overview suggests a **Restart every 6 hours** as long as your server has no scheduled restart yet. A regular restart frees up memory.

- **Create** creates the scheduled task right away. It only runs while your server is on.
- **Customize** opens the **Schedules** page with these values so you can change them first, see [Set up scheduled tasks](/tutorials/gameserver/set-up-scheduled-tasks).
- The cross hides the hint.

![Recommendation "Restart every 6 hours" in the overview with the "Create" and "Customize" buttons highlighted](images/06-empfehlung-neustart.en.webp)

When your server reaches its limits, the dashboard also shows recommendations, e.g. for more memory, more storage or a faster class. **Hide** hides a recommendation. Only the owner of the team can book a change. As a member you see **Only the owner can change this** and can pass the change on with **Suggest to the owner**.

## Change the display name

The display name is the name your server has in the dashboard. Nothing changes in the game. You set the server name players see in the game in the [Config Editor](/tutorials/gameserver/use-config-editor) or in your game's files.

1. **Open the dialog**\
   Open the **Actions** dropdown and select **Change Display Name**. Alternatively, click your server's name in the header.

   ![Open "Actions" dropdown in the header with the "Change display name" entry highlighted](images/04-aktionen-anzeigename-aendern.en.webp)

2. **Enter the name**\
   Enter the new name in the **Display Name** field. It must be between 3 and 100 characters long.

3. **Save**\
   Click **Save**.

You need the **Change Display Name** permission for this. The name cannot be changed while the server is expired or suspended.

## Track changes

There is no separate log per server. Many changes to your server do show up in your team's **Team Activity**, e.g. edited, uploaded or deleted files, changes in the Config Editor, to schedules, to the subdomain, to worlds and to players. You open it on the teams page via **Activity**. You need the **View Team Activity** permission for this. See [Create and switch teams](/tutorials/general/teams/create-and-switch-teams).

## Next steps

- [Understand network and ports](/tutorials/gameserver/understand-network-and-ports)
- [Use console](/tutorials/gameserver/use-console)
- [Set up scheduled tasks](/tutorials/gameserver/set-up-scheduled-tasks)
- [Understand startup errors](/tutorials/gameserver/understand-startup-errors)

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
