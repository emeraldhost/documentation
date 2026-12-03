---
slug: "transfer-domain-away"
language: "en"
title: "How to Move Your Domain to Another Provider"
description: "Retrieve the Auth-Code of your domain, check the transfer lock and DNSSEC first and start the move at the new provider"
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
short_title: "Move Domain"
sort: 13
related: ["domains/change-nameservers-and-dnssec", "domains/transfer-domain-to-another-team", "domains/transfer-domain-to-emeraldhost", "domains/understand-domain-status"]
---

If you want to keep your domain with another domain provider, you need the **Auth-Code**. This is a transfer code that proves to the new provider that you are allowed to move the domain. You find it in your domain's dashboard in the **Transfer** box.

> [!NOTE]
> If the domain should stay with EmeraldHost and only move to another team or user, you do not need an Auth-Code. Use [Transfer a domain to another team or user](/tutorials/domains/transfer-domain-to-another-team) instead.

## Check before the move

!["Transfer" box with the transfer lock "Inactive" (1) and the "Retrieve Auth-Code" button (2)](images/01-transfer-box.en.webp)

In the dashboard, open the **Domain** tab, click your domain and look at the **Transfer** box in the **Overview**. Check these points before the move:

| Point | What you check |
| --- | --- |
| Status | The domain must be active. If it has expired, is in redemption or is suspended, the Auth-Code cannot be retrieved. Restore an expired domain first. |
| Transfer lock | **Transfer lock** must show **Inactive**, then the domain can be transferred to another provider. You cannot switch the lock yourself. If it shows **Active**, contact support. |
| DNSSEC | If DNSSEC is active, the box shows a note. Switch DNSSEC off before the transfer and on again at the new provider afterwards, otherwise the domain may not resolve in between. |
| Permission | Only the team owner can retrieve the Auth-Code. This is covered by the **Retrieve Auth Code for Provider Transfer** permission. Without it you do not see the button. |

To learn how to switch DNSSEC off, see [Change nameservers and set up DNSSEC](/tutorials/domains/change-nameservers-and-dnssec). Also agree with your new provider on which nameservers and DNS records your domain gets there, so that your website and email keep working after the move.

## Retrieve the Auth-Code

1. **Open the Transfer box**\
   Open your domain's dashboard and go to the **Transfer** box in the **Overview**.

2. **Retrieve the code**\
   Click **Retrieve Auth-Code**. The code is hidden at first.

3. **Show or copy the code**\
   The eye icon reveals the code, the copy icon next to it copies it.

   !["Transfer" box with the retrieved auth code shown and the icons to hide or show and to copy it highlighted (1)](images/02-auth-code-anzeigen.en.webp)

> [!WARNING]
> Every retrieval creates a new Auth-Code at the registry. Any code retrieved before becomes invalid. Each time, you get the notification "New transfer code created". So only retrieve the code when you want to start the move, and always use the most recent one. You can retrieve the code at most three times per hour.

> [!CAUTION]
> The Auth-Code allows the domain to be moved. Only share it with trusted parties. If you get the notification about a new transfer code without retrieving it yourself, contact support immediately.

## Start the move at the new provider

The **Transfer** box sums up the process in three steps:

1. **Retrieve and copy the Auth-Code**\
   As described above.

2. **Start the transfer at the new provider**\
   Start the transfer at your new provider and enter the Auth-Code there.

3. **Approve the transfer**\
   Approve the transfer in the confirmation email.

## After the move

As soon as the domain has arrived at your new provider, you get the notification "Domain transferred away". The domain then has the status **Transferred away**, and its dashboard is no longer reachable.

> [!TIP]
> If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard and name the affected domain, e.g. `emerald.game`.
