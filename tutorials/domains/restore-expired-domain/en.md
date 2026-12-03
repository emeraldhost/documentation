---
slug: "restore-expired-domain"
language: "en"
title: "How to Restore an Expired Domain"
description: "Bring an expired domain back from the redemption phase before it is permanently deleted"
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
short_title: "Restore Domain"
sort: 12
related: ["domains/renew-domain", "domains/manage-domain-contacts", "domains/understand-domain-status", "general/billing/manage-payment-methods"]
---

If a domain is not renewed, it enters the **redemption phase** after expiry. During this time you can get it back for a fee. Once the deadline passes, the domain is permanently deleted.

## Prerequisites

- Only the team owner can restore a domain. This is covered by the **Renew Servers & Domains** permission, which only the team owner has. Other team members see a corresponding note in the dialog.
- Owner data must be stored for the domain. If it is missing, you see the note **Add owner data**, see below.

## Check whether your domain can be restored

!["Domain information" box of an expired domain with the notice "Your domain has expired." and the remaining time highlighted (1), below it the status "Redemption possible"](images/01-wiederherstellung-moeglich.en.webp)

In the dashboard, open the **Domain** tab. In the domain list, a restorable domain shows "Restorable for …" with the remaining time. When you click the domain, you see:

- the status **Redemption possible** in the **Domain information** box,
- the note "Your domain has expired." with the remaining time,
- the **Restore** button at the top of the dashboard.

During this phase the domain is read-only: DNS records, redirects, nameservers and contacts cannot be changed. The only possible action is the restore.

> [!NOTE]
> If your domain has just reached its expiry day and was scheduled for deletion, the dashboard first shows the note **Renewal no longer possible**. As soon as the domain has been deleted at the registry, you can restore it.

## Restore your domain

1. **Open the restore**\
   Click **Restore** at the top of the dashboard. Alternatively, choose the entry in the **Actions** dropdown or in the row menu of the domain list. The **Restore domain** dialog opens and shows the time you have left.

   ![Header bar of an expired domain with the status "EXPIRED" and the "Restore" button highlighted](images/02-wiederherstellen-button.en.webp)

2. **Wait for the price**\
   When the dialog opens, the dashboard asks the registry for the current price. Meanwhile it shows "Determining price …".

3. **Choose a payment method**\
   In the **Payment method** step, choose how you want to pay.

   !["Restore domain" dialog at the "Payment method" step with the remaining time, the chosen saved credit card (1) and the amount of €26.22 under "Total" (2)](images/03-domain-wiederherstellen-dialog.en.webp)

4. **Check the overview**\
   The **Overview** step shows **Expired on**, the **Restore deadline**, your payment method and the amount under **Total**.

   !["Restore domain" dialog at the "Overview" step with Expired on and Restore deadline (1), the credit card as payment method and the amount under "Total" (2)](images/04-uebersicht-pruefen.en.webp)

5. **Restore**\
   Click **Restore**.

The restore recovers your domain from the redemption phase and renews it. It is a one-time payment without recurring costs.

> [!IMPORTANT]
> You only see what the restore costs in the dialog. The price depends on the phase the domain is currently in at the registry and can therefore differ from the normal renewal price.

> [!CAUTION]
> Once the deadline passes, the domain is permanently deleted and can no longer be recovered. So do not wait until the last day.

## Add owner data

For some domains no owner data is stored yet. In that case **Restore** first opens the **Add owner data** dialog. Pick one of your domain contacts there or create a new one and click **Save owner data**. The contact becomes owner and admin of the domain and is registered with the registrar when the domain is restored. Learn more in [Manage domain contacts](/tutorials/domains/manage-domain-contacts).

## If the restore does not work

- **"Price could not be determined"**\
  The registry is currently unreachable or the deadline has already passed. Without a price, the restore cannot be booked. Try again shortly.
- An order is already in progress\
  If the dashboard reports that an order is already in progress for the domain (this message is currently shown in German), a restore or renewal is already running. Only one of them can run for a domain at a time. Wait until the running order has finished.
- No valid owner stored\
  If the dashboard reports that no valid owner handle is stored for the domain (this message is currently shown in German), contact support.

> [!TIP]
> To avoid this in the future, set up auto-renewal after the restore, as described in [Renew a domain](/tutorials/domains/renew-domain). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
