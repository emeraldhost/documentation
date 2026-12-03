---
slug: "transfer-server"
language: "en"
title: "How to Transfer Your Game Server to Another Team or User"
description: "Move a game server to another team, transfer it to another user and change its display name"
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
short_title: "Transfer Server"
sort: 22
related: ["gameserver/change-subdomain", "gameserver/use-instances", "gameserver/create-backup", "gameserver/set-up-scheduled-tasks", "general/teams/transfer-services"]
---

With **Transfer Server** you move your server to another team or hand it over to another user. This is useful, for example, if a fellow player should manage the server themselves from now on.

## Open Transfer Server

1. **Open actions**\
   Open your server's dashboard and click the **Actions** dropdown.

2. **Select Transfer Server**\
   Select **Transfer Server**. The dialog offers two tabs: **Change Team** and **Transfer to User**.

   ![Open "Actions" dropdown with the "Transfer Server" entry highlighted](images/01-aktionen-server-uebertragen.en.webp)

## Move to Another Team

1. **Open Change Team**\
   Select the **Change Team** tab in the dialog.

   !["Transfer Server" dialog with the tabs "Change Team" and "Transfer to User" highlighted](images/02-server-uebertragen-tabs.en.webp)

2. **Select the target team**\
   Select one of your teams as the new destination.

3. **Move the server**\
   Click **Move now**. The move takes effect immediately.

> [!NOTE]
> If you don't own any other teams, you see the notice "You don't own any other teams to move this server to." In this case, use the **Transfer to User** tab.

## Transfer to Another User

1. **Open Transfer to User**\
   Select the **Transfer to User** tab in the dialog.

2. **Enter the recipient**\
   In the recipient field, enter the username or e-mail address of the new owner.

   !["Transfer Server" dialog on the "Transfer to User" tab with the username "luca" in the "Recipient" field (1) and the "Send request" button highlighted (2)](images/03-nutzer-uebertragen.en.webp)

3. **Send the request**\
   Send the request. The recipient receives a request and has 7 days to accept it.

> [!IMPORTANT]
> Check the recipient carefully before sending the request. Once they accept it, the server belongs to them.

> [!TIP]
> Create a backup before the transfer so you have a saved state of your server. You can find out how under [Create Backup](/tutorials/gameserver/create-backup).

## Change the Display Name

The display name is the name of your server in the dashboard. The server name players see in-game does not change.

1. **Select Change Display Name**\
   Open the **Actions** dropdown and select **Change Display Name**.

2. **Enter the new name**\
   Enter the new name in the **Display Name** field.

3. **Save**\
   Click **Save**.

> [!TIP]
> If you want to change the address players use to reach your server, see [Change Subdomain](/tutorials/gameserver/change-subdomain).

To learn how transfers also work for root servers and TeamSpeak servers and how the recipient accepts them, see [Transfer servers](/tutorials/general/teams/transfer-services).
