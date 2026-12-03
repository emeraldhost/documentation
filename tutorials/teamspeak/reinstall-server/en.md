---
slug: "reinstall-server"
language: "en"
title: "How to Reinstall Your TeamSpeak Server"
description: "Reinstall a TeamSpeak server completely, save a backup first and get your admin rights and settings back afterwards"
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
short_title: "Reinstall Server"
sort: 7
related: ["teamspeak/create-and-restore-backups", "teamspeak/create-privilege-key", "teamspeak/overview-and-settings"]
---

A **reinstall** resets your TeamSpeak server completely to its initial state. This makes sense if you want to start from scratch, e.g. because permissions and groups are so messed up that you cannot repair them anymore.

> [!CAUTION]
> A reinstall permanently deletes all channels, groups and settings. Create a backup first so you can go back to the old state if needed. Learn how in [Create and restore TeamSpeak backups](/tutorials/teamspeak/create-and-restore-backups).

## What happens during a reinstall

Your previous virtual TeamSpeak server is deleted and created again under the same address.

| Deleted | Kept |
| --- | --- |
| All channels | The address with port |
| All server groups, permissions and group assignments | The number of your booked slots |
| Server name, welcome message and security level | Your runtime |
| All tokens and bans | Your backups |

After the reinstall, your server has its default name again. Your users can keep connecting with the same address.

## Prerequisites

- In your team, you have the **Reinstall Server** permission.
- Your server has neither expired nor been suspended. In those cases, **Reinstall** is greyed out.

## Reinstall the server

1. **Create a backup**\
   In the left sidebar, click **Backups** and create a backup of the current state.

2. **Open the reinstall**\
   On the right in the header, open the **Actions** dropdown and choose **Reinstall**. The **Reinstall TeamSpeak Server** dialog opens.

   ![Header of the TeamSpeak server with the "Actions" dropdown open and the "Reinstall" entry highlighted (1)](images/02-neuinstallation-oeffnen.en.webp)

3. **Read the notice**\
   The dialog points out that all data will be permanently lost and that the action cannot be undone.

4. **Confirm the reinstall**\
   Click **Yes, reinstall**, or **Cancel** to leave everything as it is. You receive the message "Your TeamSpeak server is being reinstalled. This may take a few minutes."

   !["Reinstall TeamSpeak Server" dialog with the warning and the "Yes, reinstall" button highlighted (1)](images/04-neuinstallation-bestaetigen.en.webp)

The team owner is notified as soon as the reinstall has finished or failed. If "The reinstall could not be started. Please try again in a moment." appears instead, wait a moment and try again.

## After the reinstall

1. **Check the status**\
   Look in the header or in the **Overview** whether your server is **Running**. If it shows **Offline**, click **Start**.

2. **Get admin rights**\
   Since all group assignments were deleted, you have no admin rights at first. Under **Tokens**, create a new token for the "Server Admin" group and redeem it in the TeamSpeak client. Learn how in [Grant admin rights with a token](/tutorials/teamspeak/create-privilege-key).

3. **Bring back the old state or set up from scratch**\
   If you want your channels, groups and permissions back, restore your backup under **Backups**. Otherwise, set up the server from scratch and adjust the server name, welcome message and security level under **Settings**.

> [!IMPORTANT]
> After a reinstall, the automatic start of your server is switched off. If the TeamSpeak software on the host system is restarted, e.g. after maintenance, your server therefore stays off. If it shows **Offline**, start it with **Start** in the header.

> [!TIP]
> If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
