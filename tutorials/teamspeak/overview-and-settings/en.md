---
slug: "overview-and-settings"
language: "en"
title: "How to Manage Your TeamSpeak Server in the Dashboard"
description: "View the status, address and server tree of your TeamSpeak server, start and stop it and change its name, welcome message and security level"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "teamspeak"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Overview and Settings"
sort: 1
related: ["teamspeak/create-privilege-key", "teamspeak/create-and-restore-backups", "teamspeak/serverquery-login", "domains/connect-server-to-domain"]
---

In the **dashboard** of your TeamSpeak server, you can see at a glance whether your server is running, which address it can be reached at and who is connected right now. From here, you start and stop the server, change its name and welcome message and see how many users were online over time.

## Open the dashboard

1. **Open the dashboard**\
   Sign in and open the dashboard.

2. **Select your TeamSpeak server**\
   Switch to the **TeamSpeak** tab if needed and click your TeamSpeak server in the list. Its dashboard opens on the **Overview** page.

In the left sidebar, under **Management**, you find every area of your server: **Overview**, **Settings**, **Scheduled Tasks**, **Backups**, **Tokens**, **Bans** and **Metrics**. If an entry is greyed out, you are missing the matching permission in your team (see [Team permissions](#team-permissions)).

## The overview

### Server information

The **Server Information** box shows the most important data of your server:

| Row | Meaning |
| --- | --- |
| **Status** | Whether your server is running (**Running**), starting (**Starting**), stopping (**Stopping**) or off (**Offline**). |
| **Uptime** | How long the server has been running without interruption. While it is off, the uptime is zero. |
| **Clients Online** | How many users are connected right now and how many slots you have in total, e.g. `3 / 25`. ServerQuery connections are not counted. |
| **IP Address** | The address with port you use to connect in the TeamSpeak client, e.g. `169.254.169.254:9987`. One click copies it. |
| **Query Port** | The port for ServerQuery access, e.g. for tools like YaTQA. One click copies it. |
| **Version** | The TeamSpeak version running on your server. |
| **Location** | The data center your server is located in. |
| **Expires** | When your booked runtime ends. One click opens the renewal dialog. |

!["Server Information" card of a running TeamSpeak server with the status "Running" (1) and the IP address with port (2) highlighted](images/01-server-informationen.en.webp)

Below, you see whether automatic renewal is active. Learn how renewing works in [Renew services](/tutorials/general/billing/renew-services).

> [!TIP]
> You also find the address in the header below the server name. One click on it copies it as well. Learn how to set up ServerQuery access in [ServerQuery Login](/tutorials/teamspeak/serverquery-login).

### Resource usage

The **Resource Usage** box shows how many **Slots** are in use right now and how many **Backups** you have already created. A slot is a place for one user connected at the same time. With **Change Resources**, you book more slots or backup slots. Learn more in [Upgrade or downgrade](/tutorials/general/billing/upgrade-or-downgrade).

### Server tree

The server tree shows, in a box of its own below the name of your server, the channels and the users currently in them, as in the TeamSpeak client. The view refreshes by itself every 30 seconds.

![Server tree with the server name, the channels Lobby, Minecraft and AFK and the users currently connected](images/02-server-baum.en.webp)

If "Failed to load TeamSpeak viewer" appears, your server cannot be reached right now, e.g. because it is stopped.

## Start, stop and restart the server

You find the buttons for this on the right in the header of your server.

1. **Start the server**\
   If your server is **Offline**, click **Start**. The server starts right away, the status changes to **Starting** and then to **Running**.

   ![Buttons of a stopped TeamSpeak server with the "Start" button highlighted (1) and "Actions" next to it](images/03-server-starten.en.webp)

2. **Stop the server**\
   If your server is running, click **Stop**. The **Confirm Stop** dialog opens and points out that every currently connected user will be disconnected. Click **Stop** to turn the server off.

   !["Confirm Stop" dialog with the notice that all connected users are disconnected and the "Stop" button highlighted (1)](images/04-stoppen-bestaetigen.en.webp)

3. **Restart the server**\
   Open the **Actions** dropdown and choose **Restart**, or click the restart icon in the status bar at the top. Confirm in the **Confirm Restart** dialog with **Restart**. The running server is interrupted briefly.

   ![Header of a running TeamSpeak server with the "Actions" dropdown open and the "Restart" entry highlighted (1)](images/05-server-neu-starten.en.webp)

> [!TIP]
> If you hold Shift while clicking, the action runs without confirmation.

The buttons are locked when your server has expired or is suspended, when maintenance is running on the host system (the status then shows **Maintenance**) or when you are missing the **Start & Stop** permission.

## Change the settings

Under **Settings**, you change how your server appears in the TeamSpeak client. The changes apply immediately, no restart is needed.

1. **Open the settings**\
   In the left sidebar, click **Settings**. The current values are loaded directly from your server.

2. **Adjust the values**\
   In the **Server Settings** box, change the fields you want (see the table below).

3. **Save**\
   Click **Save**. You receive the message "Your settings have been saved."

   !["Server Settings" card with server name, welcome message and security level 25 and the "Save" button highlighted (1)](images/06-einstellungen-speichern.en.webp)

| Field | Meaning |
| --- | --- |
| **Server Name** | The name users see in the TeamSpeak client. Required, 3 to 64 characters. |
| **Welcome Message** | The message users see when they connect. Optional, up to 1024 characters. |
| **Security Level** | The level a user's identity must have at least so they can connect. Allowed values are 8 to 100. The higher the value, the higher the level of the identity has to be. |

> [!WARNING]
> If the server name and welcome message are empty after loading and the security level shows `8`, your server could not deliver the current values right now, e.g. because it is stopped. Do not save in that case, otherwise you overwrite your welcome message and reset the security level. Start the server and open the page again.

You do not set a server password or the number of slots on this page. You book more slots via **Change Resources**.

The name your server has in the dashboard is separate from this. You change it via **Actions** → **Change Display Name**. Nothing changes in the TeamSpeak client.

## View the metrics

Under **Metrics**, you see the history of your server as charts:

| Chart | What it shows |
| --- | --- |
| **Users online** | How many users were connected to your server. |
| **Network traffic** | How much data your server receives (**Incoming**) and sends (**Outgoing**), in MiB/s. |

At the top, you choose the period (**Hour**, **Day**, **Week**, **Month**, **Year**) and whether you want to see the average (**Ø**), the highest value (**Max**) or the lowest value (**Min**).

![Header of the "Metrics" page with the periods Hour to Year with "Day" selected (1) and Ø, Max and Min with "Ø" selected (2)](images/07-metriken-zeitraum.en.webp)

## More actions

In the **Actions** dropdown on the right in the header, you also find:

| Action | Description |
| --- | --- |
| **Reinstall** | Resets your server completely. All channels, groups and settings are lost. See [Reinstall your TeamSpeak server](/tutorials/teamspeak/reinstall-server). |
| **Change Resources** | Book more or fewer slots or backup slots. |
| **Addons** | Only appears if there are addons for your package. |
| **Transfer Server** | Hand the server over to another team or another user. See [Transfer services](/tutorials/general/teams/transfer-services). |
| **Change Display Name** | Change the name the server has in the dashboard. |

You find the **Renew** button in the status bar at the top right.

## Team permissions

If you manage the server in a team, the team owner decides who may do what. These permissions exist for TeamSpeak:

| Permission | Allows |
| --- | --- |
| **Open Server** | Open the server's dashboard. Without this permission, the server stays in the list but cannot be opened. |
| **Start & Stop** | Start, stop and restart the server. |
| **TeamSpeak Settings** | Use the **Settings** page. |
| **Change Display Name** | Change the name in the dashboard. |
| **Backups** | Create, restore and delete backups. |
| **Privilege Keys (Tokens)** | Create and delete tokens, including for admin rights. |
| **Bans** | View and lift bans. |
| **Metrics** | View the metrics. |
| **Scheduled Tasks** | [Set up scheduled tasks](/tutorials/teamspeak/set-up-scheduled-tasks). |
| **Reinstall Server** | Reinstall the server. |
| **Manage Addons** | Add or remove addons. Team owner only. |

**Change Resources**, **Transfer Server** and **Renew Servers & Domains** are reserved for the team owner as well. Learn how to assign roles in [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).

## Expired or suspended server

- **Expired**\
  If your runtime has expired, the renewal dialog opens automatically when you open the dashboard. Subpages such as **Settings** or **Backups** send you back to the **Overview**, and you can neither start nor reinstall the server until you have renewed it. Learn what happens next in [Expiry and deletion](/tutorials/general/billing/expiry-and-deletion).
- **Suspended**\
  If our team has suspended your server, you see a notice at the top. While it is suspended, you cannot start it or change anything about it. Please contact support in that case.

> [!TIP]
> Next, you should get admin rights on your server. Learn how in [Grant admin rights with a token](/tutorials/teamspeak/create-privilege-key). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
