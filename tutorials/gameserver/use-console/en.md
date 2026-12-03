---
slug: "use-console"
language: "en"
title: "How to Use the Console of Your Game Server"
description: "Open the live console of your game server, follow its output and send commands directly to the server"
tags: []
date: "2026-10-20"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Use Console"
sort: 2
related: ["gameserver/set-up-scheduled-tasks", "gameserver/server-overview-and-power", "gameserver/understand-startup-errors", "gameserver/view-metrics"]
---

In the **Console** of your server's dashboard you see live what your server outputs, and you can send commands directly to it. This lets you check whether your server starts cleanly, find error messages or run admin commands without being in the game yourself.

> [!NOTE]
> To use the console, you need the **Console: Send Commands** permission in your team. Without it, the **Console** entry in the sidebar is grayed out, and in the **Overview** the **Live Console** box shows the hint "No access to the console" instead of the output. In that case, ask the owner or an admin of your team. Learn more in [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).

## Open the live console

Open your server's dashboard and click **Console** in the left sidebar. There you find the **Live Console** box with your server's current output.

You also see the **Live Console** in your server's **Overview**. You can enter commands directly there as well.

## Open the console in a separate window

On a larger screen, e.g. on a PC or laptop, you can detach the console from the page. This way you keep an eye on the output while you continue working in the dashboard.

1. **Open the menu**\
   Click the **Detach console** icon at the top right of the **Live Console** box.

2. **Choose a window type**\
   Choose one of the two options:

   - **Floating window:** The console appears as a movable window inside the dashboard.
   - **New browser window:** The console opens in a separate window of your browser.

   ![Open menu of the "Detach console" icon at the top right of the "Live Console" box with the entries "Floating window" and "New browser window" (1)](images/01-konsole-loesen.en.webp)

3. **Bring the console back**\
   While the console is detached, the box shows the hint "Console detached". Click **Bring back** to return it to the page.

The detached window also has buttons to start, stop and restart your server.

> [!TIP]
> If you see the message "Your browser blocked the window. Allow pop-ups for this site.", allow pop-ups for the dashboard in your browser and try again.

## Send a command

1. **Enter the command**\
   Click the **Enter a command...** input field of the **Live Console** and type your command.

2. **Enter it without a slash**\
   Enter the command without a `/` at the beginning, only the command itself. If you hover over the slash icon to the left of the input field, you see the hint "You don't need to type a slash (/) - just enter the command".

3. **Send it**\
   Press `Enter` or click the send button on the right. The command is sent to your server and the response appears in the console.

   ![Bottom lines of the live console with the command "say Der Server startet in 5 Minuten neu" without a slash in the input field, the slash icon to its left (1) and the send button to its right (2) highlighted](images/02-befehl-senden.en.webp)

Which commands are available depends on the game. In Minecraft, for example, this command sends a message to all players:

```text
say The server restarts in 5 minutes
```

> [!NOTE]
> In the game you type many commands into the chat with a `/` in front, e.g. `/op`. In the console you leave out the `/` and only enter `op`.

## Dashboard actions in the console

Some areas of the dashboard send your changes to the console as a command, e.g. the **Players** page for Minecraft. If you make a player an operator there, you see a message like this in the console:

```text
System chat: Made <Name> a server operator
```

This lets you check in the console whether an action has reached your server. To learn more about operators, see [Minecraft Grant OP Rights](/tutorials/gameserver/minecraft/grant-op-rights).

## Messages in the console

| Message | Meaning |
| --- | --- |
| "Console is not ready yet" / "Waiting for connection..." | The connection to the console is being set up. Wait a moment. |
| "Connection lost, retrying..." | The connection dropped and is restored automatically. |
| "Server unreachable" | Your server cannot be reached right now. Click **Try again** later. |
| "Server expired" | Your server's runtime has ended, so the console is off. The notice shows how much time you have left. After that, all data is deleted permanently. If you renew before then, it keeps running with all its data. |
| "Server suspended" | Your server has been suspended. Use **Create ticket** to contact our support. |

How to renew an expired server is explained in [Renew Server](/tutorials/gameserver/renew-server).

> [!TIP]
> You don't have to enter commands that should run regularly by hand every time. The **Send command** action runs them automatically. Learn more in [Set Up Scheduled Tasks](/tutorials/gameserver/set-up-scheduled-tasks).
