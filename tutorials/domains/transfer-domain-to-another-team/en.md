---
slug: "transfer-domain-to-another-team"
language: "en"
title: "How to Transfer Your Domain to Another Team or User"
description: "Move a domain to another team you own, transfer it to another EmeraldHost user and accept a transfer"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Transfer Domain"
sort: 14
related: ["domains/transfer-domain-away", "domains/manage-domain-contacts", "domains/renew-domain", "general/teams/transfer-services"]
---

With **Transfer Domain** you move a domain to another of your teams or hand it over to another user at EmeraldHost. The domain stays with us, so no Auth-Code is needed. This is handy, for example, when a fellow player should manage the domain from now on.

## Prerequisites

- Only the team owner can transfer a domain. This is covered by the **Transfer Domain** permission, which only the team owner has.
- The domain must not be expired, in redemption or suspended.
- No other transfer may be pending for the domain.

## Open Transfer Domain

1. **Open Actions**\
   In the dashboard, open the **Domain** tab, click your domain and open the **Actions** dropdown at the top.

2. **Choose Transfer Domain**\
   Choose **Transfer Domain**. The dialog offers two tabs: **Switch team** and **Transfer to user**.

   ![Open "Actions" dropdown of the domain management with the "Transfer Domain" entry highlighted](images/01-domain-uebertragen-menue.en.webp)

## Move to another team you own

1. **Open Switch team**\
   In the dialog, choose the **Switch team** tab.

2. **Choose the target team**\
   Under **Target team**, choose one of the teams you own.

   !["Transfer Domain" dialog on the "Switch team" tab (1) with the chosen target team "max.mustermann's Team" (2) and the "Move now" button (3)](images/02-team-wechseln.en.webp)

3. **Move the domain**\
   Click **Move now**. The move takes effect immediately and is free. The domain contacts stay unchanged.

> [!NOTE]
> If you do not own any other teams, the note "You don't own any other teams to move this domain to." appears. To learn how to create a team, see [Create and switch teams](/tutorials/general/teams/create-and-switch-teams).

## Transfer to another user

1. **Open Transfer to user**\
   In the dialog, choose the **Transfer to user** tab.

2. **Enter the recipient**\
   In the **Recipient** field, enter the username or email address of the new owner.

   !["Transfer Domain" dialog on the "Transfer to user" tab with the recipient "luca" (1) and the "Send request" button (2)](images/03-nutzer-uebertragen.en.webp)

3. **Send the request**\
   Click **Send request**. The recipient receives a request and has 7 days to accept it.

While the request is open, the dashboard shows the note **Transfer pending**. With **Cancel Transfer** you withdraw the request.

> [!IMPORTANT]
> Check the recipient carefully before you send the request. Once they accept, the domain belongs to them and their contact is set as the owner. Any auto-renewal you had set up ends with it.

### Domain extensions with a paid owner change

For some domain extensions the registry charges for an owner change. For such domains the tab shows the note "This TLD charges for an owner change" instead of the form. In that case, give the new owner the Auth-Code: **View Auth-Code** takes you to the **Transfer** box, where you retrieve it. The new owner then pulls the domain to their account with a regular transfer order. How this works for them is described in [Transfer a domain to EmeraldHost](/tutorials/domains/transfer-domain-to-emeraldhost), how you retrieve the code in [Move a domain to another provider](/tutorials/domains/transfer-domain-away).

> [!WARNING]
> This transfer order resets the domain's DNS zone, so all DNS records are lost. The new owner sets them up again afterwards.

## Accept a transfer

When someone offers you a domain, you get a notification and an email. In addition, your dashboard shows the note **Incoming domain transfer** with the buttons **Accept** and **Decline**.

1. **Open the transfer**\
   Click **Accept** in the note. The **Accept Domain Transfer** dialog opens.

   !["Incoming domain transfer" notice on the dashboard start page: luca wants to transfer the domain emerald.game to you, with the "Accept" button highlighted and "Decline" next to it](images/04-eingehende-uebertragung.en.webp)

2. **Review the details**\
   The **Overview** step shows the domain, the sender and that the transfer is free. The domain keeps its current term, and you only pay for future renewals.

3. **Select the team**\
   If you own several teams, choose the team that should receive the domain in the **Select Team** step. You must be the owner of that team.

4. **Choose the owner contact**\
   In the **Owner Contact** step, pick one of your domain contacts under **Existing contact** or create one under **New contact**. This contact is set as the domain's owner after the transfer. Contacts without a phone number cannot be selected.

   !["Accept Domain Transfer" dialog at the "Owner Contact" step with the "Existing contact" tab (1) and the chosen contact "Max Mustermann" (2)](images/05-inhaber-kontakt-waehlen.en.webp)

5. **Confirm**\
   Check the summary in the **Confirm** step and click **Accept Transfer**.

> [!NOTE]
> After the transfer, auto-renewal is switched off for the domain. To learn how to switch it on again, see [Renew a domain](/tutorials/domains/renew-domain).

If you do not want to take over the domain, click **Decline** in the note and confirm in the **Decline transfer?** dialog with **Decline**. The domain then stays with the sender, who can offer it to you again later. If you do not accept the request within 7 days, it expires.

> [!TIP]
> You transfer servers in a similar way, see [Transfer services](/tutorials/general/teams/transfer-services). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
