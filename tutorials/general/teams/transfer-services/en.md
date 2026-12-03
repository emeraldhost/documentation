---
slug: "transfer-services"
language: "en"
title: "How to Move a Server to Another Team or Transfer It to Another User"
description: "Move game servers, VPS and TeamSpeak servers to a team you own, transfer them to another user and accept transfers"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Transfer Servers"
sort: 3
related: ["general/teams/create-and-switch-teams", "general/teams/leave-or-delete-team", "gameserver/transfer-server", "domains/transfer-domain-to-another-team"]
---

With **Transfer Server** you move a game server, VPS or TeamSpeak server to another team you own, or hand it over to another user. Here you learn how both work, how the recipient accepts a transfer and what changes afterwards.

## Move or transfer?

| Option | When to use it | Process |
| --- | --- | --- |
| **Change Team** | The server should go to another team you own. | Immediate, no confirmation |
| **Transfer to User** | Another person should own and pay for the server from now on. | A request the recipient must accept within 7 days |

Domains are transferred in a separate way, see [Transfer a domain to another team](/tutorials/domains/transfer-domain-to-another-team).

## Prerequisites

- You are the **owner** of the team the server belongs to. Only the owner has the **Transfer Server** permission, see [Manage roles and permissions in a team](/tutorials/general/teams/manage-roles-and-permissions).
- You are currently working in this team.
- The server is neither expired nor suspended.
- No other transfer request is open for the server.
- It is not a trial server. Trial servers cannot be transferred.

## Open Transfer Server

1. **Open the menu**\
   Open your server's dashboard and click the dropdown at the top. For a game server it is called **Actions**, for a VPS or TeamSpeak server **More**.

2. **Select Transfer Server**\
   Select **Transfer Server**. The dialog offers the tabs **Change Team** and **Transfer to User**.

   ![Open "Actions" dropdown in the server management (1) with the "Transfer Server" entry highlighted (2)](images/02-server-uebertragen-waehlen.en.webp)

If the entry is greyed out, you lack the **Transfer Server** permission, the server has expired or is suspended, or it is a trial server.

## Move to a team you own

1. **Open Change Team**\
   Select the **Change Team** tab in the dialog.

2. **Select the target team**\
   Pick one of your teams under **Target team**. Only teams you own are listed.

3. **Move the server**\
   Click **Move now**. The move takes effect immediately, and you land on the dashboard start page.

   !["Transfer Server" dialog with the "Change Team" tab (1), the selected target team max.mustermann's Team (2) and the "Move now" button (3)](images/03-in-eigenes-team-verschieben.en.webp)

> [!NOTE]
> If you don't own any other teams, you see the notice "You don't own any other teams to move this server to." You learn how to create a team in [Create and switch teams and invite members](/tutorials/general/teams/create-and-switch-teams).

## Transfer to another user

1. **Open Transfer to User**\
   Select the **Transfer to User** tab in the dialog.

2. **Enter the recipient**\
   Under **Recipient**, enter the username or email address of the new owner. The recipient needs an EmeraldHost account for this.

3. **Send the request**\
   Click **Send request**. The recipient has 7 days to accept the request.

   !["Transfer Server" dialog with the "Transfer to User" tab (1), the "Recipient" field with the username luca (2) and the "Send request" button (3)](images/03-an-anderen-nutzer-uebertragen.en.webp)

> [!IMPORTANT]
> Check the recipient carefully. Once they accept the request, the server belongs to them and you no longer have access to it.

As long as the request is open, your server's dashboard shows the notice **Transfer pending**. With **Cancel Transfer** you withdraw the request.

These messages can appear when sending:

| Message | Meaning |
| --- | --- |
| "No account found with this username or email address." | Check the spelling or ask for the username. |
| "You cannot transfer a server to yourself." | You entered your own name. For your own teams, use **Change Team**. |
| "A pending transfer already exists for this server." | Cancel the open request first. |

## Accept or decline a transfer

If someone offers you a server, you receive a notification, and **Incoming server transfer** appears on the dashboard start page.

1. **Open the request**\
   On the dashboard start page, click **Accept** on the transfer. The **Accept Server Transfer** dialog opens.

   !["Incoming server transfer" notice on the dashboard start page with the "Accept" button highlighted](images/01-uebertragung-annehmen.en.webp)

2. **Review the server**\
   The first step shows the **Server Details**: who sends you the server, its configuration and booked **Addons**.

3. **Select the target team**\
   Under **Target Team**, select the team that should receive the server. You must own this team; your personal team is always available.

   !["Accept Server Transfer" dialog, "Select Team" step: the "Target team" picker set to max.mustermann's Team (1)](images/03-ziel-team-waehlen.en.webp)

4. **Confirm the transfer**\
   Review the summary with price, expiry date and connection address and click **Accept Transfer**. Afterwards you work directly in the selected team.

   !["Accept Server Transfer" dialog, "Confirm" step: monthly price, expiry date and connection address of the server Baumeister Lobby (1), below it the transfer summary from luca to max.mustermann's Team, and the "Accept Transfer" button (2)](images/04-transfer-annehmen.en.webp)

If you do not want to take over the server, click **Decline** and confirm with **Decline** in the **Decline transfer?** dialog. The server then stays with its current owner, who can offer it to you again later.

## What changes after the transfer

| What | After the transfer |
| --- | --- |
| Term | The current term is inherited. |
| Costs | The new owner takes over all future costs of the server. |
| Automatic renewal | It is turned off, also when moving to a team you own. |
| SFTP credentials (game server) | The SFTP credentials of the new team apply. |
| Access | Only members of the new team see the server, with the permissions of their role there. |

> [!WARNING]
> Because automatic renewal is off after every transfer, the server would otherwise expire on its expiry date. Turn it back on in the new team, see [Renew services](/tutorials/general/billing/renew-services).

> [!TIP]
> Create a backup before transferring to another user, e.g. for game servers with [Create Backup](/tutorials/gameserver/create-backup). For game servers there is also the short guide [Transfer your game server](/tutorials/gameserver/transfer-server).

If something does not work, [open a support ticket in the dashboard](/tutorials/general/create-support-ticket).
