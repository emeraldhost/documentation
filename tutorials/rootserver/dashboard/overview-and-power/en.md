---
slug: "overview-and-power"
language: "en"
title: "How to Control Your Root Server: Overview, Start, Stop and Restart"
description: "Read the overview of your root server, start, shut down, force stop or restart it and change its display name"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "rootserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Overview, Start and Stop"
sort: 1
related: ["rootserver/dashboard/use-vnc-console", "rootserver/dashboard/show-or-reset-root-password", "rootserver/dashboard/reinstall-operating-system", "general/billing/renew-services"]
---

The **Overview** of your root server shows at a glance whether your server is running, how busy it is and what happened to it recently. At the top right you start, stop and restart it. This guide explains the overview and the differences between the actions, because not every action shuts your server down cleanly. In the English dashboard, your root server is called **VPS**.

## Open the overview

Open your server's dashboard. You land directly on the **Overview**. In the left sidebar under **Management** you find all other areas, e.g. **Backups**, **Network**, **Firewall**, **ISO Images**, **Schedules**, **Actions** and **Metrics**.

If an entry in the sidebar is greyed out, your team role is missing the matching permission. Hover over it to see which permission is missing. Learn how permissions are assigned in a team in [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).

## Read the header

The header is shown on every page of the dashboard:

![Header of a running rootserver with the status "Running" (1), the server ID (2) and the IP address and operating system below the name (3) highlighted](images/01-kopfzeile.en.webp)

- **Status**\
  A badge at the top left shows the current state, e.g. **Running**, **Starting**, **Stopping** or **Offline**. While the status is still being fetched, it reads **Loading…**. If maintenance is currently running on your host system and your server is not reachable, the badge shows **Maintenance**.
- **Server ID**\
  The number with # identifies your server. One click copies it, e.g. for a support ticket.
- **Name, IP address and operating system**\
  Below it you see the display name, the main IP address (one click copies it) and the installed operating system.
- **Icons**\
  The screen icon **Console** opens the VNC console, the lightning icon **Change Resources** adjusts the performance. Next to them you find **Renew**.

## Read the overview

| Area | What you see there |
| --- | --- |
| **Server Information** | **Status**, **Uptime** (how long the server has been running since its last start), **Operating System**, **CPU Type**, **IP Address**, **Location**, **Root Password** and **Expires** |
| **Current Package** | Your booked package with the **Change Package** button |
| **Resource Usage** | Current usage of CPU, RAM and **Storage**, and for packages with a traffic volume also the **Traffic** of the current month |
| **Actions** | The latest actions on your server, with the **View all** link |

The values under **Resource Usage** update automatically while the page is open. When your server is stopped, CPU, RAM and **Storage** show 0.

If **Storage** is at least 95 % full, the notice "Your storage space is full!" appears with the **Upgrade Storage Space** button.

> [!NOTE]
> The dashboard reads the used **Storage** through the QEMU Guest Agent. This is a small program inside your server's operating system that the dashboard uses to talk to the system. If it is missing, e.g. after installing your own system from an ISO, the dashboard shows 0 for storage.

Learn when your server expires and how to renew it in [Renew services](/tutorials/general/billing/renew-services).

## Start, shut down or stop the server

You find the controls at the top right of the header. Which button appears depends on the state of your server:

| Button | When it appears | What happens |
| --- | --- | --- |
| **Start** | Server is offline | The server boots. There is no confirmation. |
| **Shut Down** | Server is running | The operating system receives the signal to shut down cleanly and stops running services itself. |
| **Force Stop** | Shutdown is in progress, server is still online | The server is switched off immediately, like pulling the power plug. |

1. **Choose shut down**\
   Click **Shut Down**. The **Confirm Shutdown** dialog opens.

   ![Buttons at the top right of a running rootserver with the "Shut Down" button highlighted next to the "Actions" dropdown](images/02-herunterfahren.en.webp)

2. **Confirm**\
   Click **Shutdown** in the dialog. The server now shuts down cleanly.

3. **Force stop if needed**\
   If the operating system does not react to the shutdown, the server stays online and **Force Stop** appears at the top right. Click it and confirm in the **Confirm Force Stop** dialog.

   ![Buttons at the top right of a rootserver that is still shutting down, with the "Force Stop" button highlighted in place of "Shut Down"](images/03-stop-erzwingen.en.webp)

> [!WARNING]
> **Force Stop** ends the server immediately, without giving running programs a chance to save their data. This can lead to data loss. Only use it when the shutdown hangs.

## Restart the server

1. **Open the dropdown**\
   Click the **Actions** dropdown at the top right.

2. **Choose restart**\
   Select **Restart**. The entry only appears while your server is running and no other action is in progress.

   ![Open "Actions" dropdown of a running rootserver with the "Restart" entry highlighted](images/04-aktionen-neustarten.en.webp)

3. **Confirm**\
   Click **Restart** in the **Confirm Restart** dialog.

> [!IMPORTANT]
> **Restart** in the dashboard is a hard restart: the server is stopped immediately and then started again, without the operating system shutting down cleanly. Unsaved data can be lost. For a clean restart, run it inside the system itself, e.g. with `reboot` on Linux, or click **Shut Down** first and then **Start**.

> [!TIP]
> If you hold Shift while clicking, the action runs without confirmation and the dialog is skipped.

## When the controls are unavailable

The buttons are greyed out or hidden, or an action is refused, when:

- your server has expired or is suspended. The renewal dialog then opens automatically.
- maintenance is currently running on your host system. The tooltip then shows "Maintenance is currently in progress, actions are temporarily unavailable."
- another action is running, e.g. a backup or a reinstall. The dashboard then hides the buttons until the action has finished. If an action still gets through, the message "Server unavailable" appears.
- your team role is missing the **Start & Stop** permission.

## Change the display name

The display name is the name your server has in the dashboard. Nothing changes on the server itself, not even the hostname.

1. **Open the dialog**\
   Click the name of your server in the header, or open the **Actions** dropdown and select **Change Display Name**.

2. **Enter the name**\
   Enter the new name in the **Display Name** field. It must be between 3 and 100 characters long.

3. **Save**\
   Click **Save**.

This requires the **Change Display Name** permission in your team.

## View the history of all actions

Click **Actions** in the left sidebar. There you see every action performed on your server, newest first: e.g. **Start**, **Shutdown**, **Restart**, **Reinstallation** or **Backup**. Each action shows its status (**Completed**, **Pending**, **In Progress** or **Failed**), the time and the **Duration**.

Entries of the type **Update** appear when the dashboard writes your server's configuration, e.g. after a new root password.

## View metrics

Under **Metrics** in the left sidebar you see the history of your server as charts: **Computing power (CPU)**, **Memory (RAM)**, **Storage**, **Disk reads and writes** and **Network traffic**. At the top you choose the **Period** from **Hour** to **Year**, and under **Value shown** between **Average**, **Highest** and **Lowest**. This requires the **Metrics** permission.

> [!TIP]
> If you can no longer reach your server via SSH, the VNC console helps you out. Learn how in [Use the VNC console](/tutorials/rootserver/dashboard/use-vnc-console). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
