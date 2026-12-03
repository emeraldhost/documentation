---
slug: "leave-or-delete-team"
language: "en"
title: "How to Leave a Team, Remove Members or Delete a Team"
description: "Remove members from a team, leave a team and delete a team you own, including all preconditions"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Leave or Delete Team"
sort: 4
related: ["general/teams/create-and-switch-teams", "general/teams/manage-roles-and-permissions", "general/teams/transfer-services", "general/account/delete-account-and-export-data"]
---

Whether a member should go, you want to leave a team yourself or a team is no longer needed: here you learn how to **remove members**, **leave a team** and **delete a team** you own, and what to check beforehand.

## Remove a member

The owner and every member with the **Remove Members** permission can remove members. You can only remove members ranked below your own role. No one can remove the owner.

1. **Open Members**\
   In the left sidebar, open **My Teams** and click **Members** on the current team. For a team under **Other Teams**, you find **Members** in the menu (**⋮**) of its card.

2. **Select the member**\
   Click the member you want to remove.

   ![Member list in the "Members" dialog with the member emma selected](images/02-mitglied-auswaehlen.en.webp)

3. **Select remove**\
   Under **Remove from Team**, click **Remove**. The **Remove Member** dialog opens.

   !["Remove from Team" box in the "Members" dialog with the "Remove" button highlighted](images/03-entfernen-waehlen.en.webp)

4. **Reset SFTP passwords**\
   Leave **Reset SFTP passwords for all gameservers in this team** ticked. This way the member can no longer access the files with saved credentials.

5. **Confirm**\
   Click **Remove Member**. The member immediately loses access to all of the team's servers and domains.

   !["Remove Member" dialog with the "Reset SFTP passwords for all gameservers in this team" checkbox ticked (1) and the "Remove Member" button (2)](images/04-sftp-passwoerter-zuruecksetzen.en.webp)

> [!IMPORTANT]
> The SFTP password applies to all game servers in the team. After the reset, all other members need the new credentials as well. The reset only happens if the removed member had access to the file browser or the SFTP credentials. Where to find the new credentials is described in [Establish an SFTP connection](/tutorials/gameserver/establish-sftp-connection).

## Leave a team

Every member except the owner can leave a team. You find **Leave Team** on teams you are not currently working in. To leave your current team, switch to another team first.

1. **Open My Teams**\
   In the left sidebar, click **My Teams**.

2. **Select Leave Team**\
   Under **Other Teams**, click the menu (**⋮**) of the team and select **Leave Team**.

   ![Card of a team under "Other Teams" in which you are a moderator, with its menu (⋮) open and the "Leave Team" entry highlighted](images/02-team-verlassen-waehlen.en.webp)

3. **Confirm**\
   Click **Leave Team** again in the **Leave Team** dialog.

Afterwards you no longer have access to the team's servers and domains, and the owner receives a notification. If you had access to the file browser or the SFTP credentials, the dashboard resets the SFTP passwords of the team's game servers.

> [!NOTE]
> As the owner, you cannot leave your own team. You can only delete it.

## Change the owner

You cannot change the owner of a team. If someone else should take over your servers, transfer the servers to that person one by one. You learn how in [Move or transfer a server to another team](/tutorials/general/teams/transfer-services). Domains have their own guide: [Transfer a domain to another team](/tutorials/domains/transfer-domain-to-another-team).

## Delete a team

Only the owner can delete a team. These preconditions must be met:

| Precondition | What it means |
| --- | --- |
| Not a personal team | Your personal team can never be deleted. |
| No servers | The team must not contain any server. Expired or already deleted servers count as well. |
| No domains | The team must not contain any domain. Expired or already deleted domains count as well. |
| No open order | An order still waiting for payment or availability blocks the deletion. |

Move active servers and domains to another team first, see [Move or transfer a server to another team](/tutorials/general/teams/transfer-services).

> [!IMPORTANT]
> Expired, suspended or deleted servers and domains cannot be moved. Servers and domains that have finally expired, been deleted or moved to another provider still stay assigned to the team. If a team ever had such a server or domain, you cannot delete it yourself. **Delete Team** can still be clicked, but the deletion is refused.

1. **Switch to another team**\
   You only find **Delete Team** on teams you are not currently working in. So switch to another team first, e.g. your personal team.

2. **Select Delete Team**\
   Open **My Teams**, click the menu (**⋮**) of the team under **Other Teams** and select **Delete Team**. As long as the team still shows servers or domains, the entry is greyed out.

   ![Card of your own team without servers under "Other Teams" with its menu (⋮) open and the "Delete Team" entry highlighted](images/02-team-loeschen-waehlen.en.webp)

3. **Confirm**\
   Confirm with **Yes, delete team** in the **Delete Team** dialog.

> [!CAUTION]
> Deleting cannot be undone. All members are removed from the team.

If an order is still open, the notice "This team cannot be deleted yet because an order is still open or waiting for availability." appears. Complete or cancel open payments, see [Resume or cancel an open payment](/tutorials/general/billing/resume-or-cancel-open-payment). For an order waiting for availability, our support will help you.

> [!TIP]
> If you want to delete your whole account instead of a single team, read [Delete account and export data](/tutorials/general/account/delete-account-and-export-data). If something does not work, [open a support ticket in the dashboard](/tutorials/general/create-support-ticket).
