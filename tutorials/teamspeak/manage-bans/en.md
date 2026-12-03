---
slug: "manage-bans"
language: "en"
title: "How to Lift Bans on Your TeamSpeak Server"
description: "View banned users of your TeamSpeak server in the dashboard and lift bans so they can connect again"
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
short_title: "Lift Bans"
sort: 4
related: ["teamspeak/overview-and-settings", "teamspeak/create-privilege-key", "teamspeak/create-and-restore-backups"]
---

A **ban** locks a user out of your TeamSpeak server, e.g. by their IP address or their identity. On the **Bans** page in the dashboard, you see all active bans of your server and lift them with a few clicks when someone may come back onto your server.

> [!NOTE]
> You do not create new bans in the dashboard but in the TeamSpeak client. The dashboard shows the bans and lifts them.

## Prerequisites

- Your TeamSpeak server is running. The list is loaded live from your server.
- In your team, you have the **Bans** permission.

## View bans

1. **Open the dashboard**\
   Open the dashboard of your TeamSpeak server.

2. **Open bans**\
   In the left sidebar, click **Bans**.

   ![Sidebar of the TeamSpeak server with the "Management" group and the "Bans" entry highlighted (1)](images/02-bans-oeffnen.en.webp)

3. **Check the list**\
   The table shows all active bans. If there are many entries, the **Search bans...** field helps you.

   ![Ban list with three active bans, one of them permanent ("Never"), and the "Search bans..." field highlighted (1)](images/03-bans-liste.en.webp)

| Column | Meaning |
| --- | --- |
| **Target** | Who the ban applies to: an IP address, an identity (UID or myTeamSpeak ID) or a user name. |
| **Reason** | The reason given when the ban was created. |
| **Banned by** | Who created the ban. |
| **Created** | When the ban was created. |
| **Expires** | When the ban ends by itself. **Never** means the ban applies permanently until you lift it. |

Under **Created** and **Expires** the time is shown relative, e.g. "2 days ago" or "tomorrow". Hover over it to see the exact date and time.

> [!WARNING]
> If the page shows **No bans** although you are sure there are some, your server probably cannot be reached right now, e.g. because it is stopped. Check in the **Overview** whether it is running and reload the page afterwards.

## Lift a ban

1. **Open the menu**\
   In the row of the ban, click the menu (**…**) on the right and choose **Delete**.

   ![Ban list with the menu of the ban "Troublemaker" open and the "Delete" entry highlighted (1)](images/04-ban-loeschen.en.webp)

2. **Check the ban**\
   The **Delete Ban** dialog opens. It shows you **Target**, **Reason** and **Banned by** once more, so you lift the right ban.

   !["Delete Ban" dialog with the target, reason and creator of the ban highlighted (1)](images/05-ban-pruefen.en.webp)

3. **Confirm**\
   Click **Delete Ban**. You receive the message "The ban has been lifted." The user can join your server again right away.

> [!IMPORTANT]
> A lifted ban cannot be restored. If the user should stay banned after all, you have to ban them again in the TeamSpeak client.

If your server is suspended, you cannot lift bans. If it has expired, the **Bans** page sends you back to the **Overview** until you have renewed it.

> [!TIP]
> Learn how to grant admin rights so you can ban users in the TeamSpeak client in [Grant admin rights with a token](/tutorials/teamspeak/create-privilege-key). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
