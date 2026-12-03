---
slug: "renew-domain"
language: "en"
title: "How to Renew Your Domain or Let It Expire"
description: "Renew a domain manually, set up auto-renewal or deliberately let the domain expire"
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
short_title: "Renew Domain"
sort: 11
related: ["domains/restore-expired-domain", "domains/understand-domain-status", "general/billing/manage-payment-methods", "general/billing/top-up-balance"]
---

A domain always runs for a fixed **term** of one or more years. To keep it, renew it in time, either yourself with **Renew** or automatically with **Auto-renewal**. If you no longer want a domain, you let it expire.

## Prerequisites

- Only the team owner can renew and set up auto-renewal. This is covered by the **Renew Servers & Domains** permission, which only the team owner has.
- The domain must be active. If it has already expired, see [Restore an expired domain](/tutorials/domains/restore-expired-domain).

## Check the expiry date

!["Domain information" box of a domain that expires soon with the notice "Your domain is expiring soon!" (1) and the expiry date under "Expires" (2)](images/01-ablaufdatum-pruefen.en.webp)

In the dashboard, open the **Domain** tab and click your domain. In the **Overview**, **Expires** in the **Domain information** box shows when your domain expires. If the domain expires soon, the note "Your domain is expiring soon!" appears there as well.

We also remind you by email before the expiry date, the first time 90 days in advance.

## Renew your domain manually

A manual renewal is only possible within the last 90 days before the expiry date. Before that, the **Renew** button is greyed out and a tooltip names the renewal window.

1. **Open the renewal**\
   Click **Renew** at the top of the dashboard. Alternatively, choose **Renew** in the **Actions** dropdown, click the date under **Expires** in the **Domain information** box, or choose **Renew** in the row menu of the domain list.

2. **Choose a period**\
   In the **Runtime** step, choose how many years you want to renew your domain for. Which periods are possible depends on the domain extension.

   !["Renew emerald.game" dialog at the "Runtime" step with the choice of 1 to 10 years highlighted and the total below it](images/02-laufzeit-waehlen.en.webp)

3. **Choose a payment method**\
   In the **Payment method** step, choose how you want to pay.

4. **Check the summary**\
   The **Summary** step shows the current and the new expiry date and the price. Check the details and complete the renewal.

A manual renewal is a one-time payment and does not switch on auto-renewal. Only one renewal per domain can be in progress at a time.

## Set up auto-renewal

With auto-renewal, we renew your domain on our own before it expires. For this you store a payment method, which is kept securely with our payment provider and charged shortly before expiry.

1. **Open the dialog**\
   In the **Domain information** box, click the **Auto-renewal** row. If it shows **Inactive**, your domain will not be renewed automatically. The **Auto-renewal** dialog opens.

   !["Domain information" box with the "Auto-renewal" row highlighted in the "Inactive" state](images/03-automatische-verlaengerung.en.webp)

2. **Choose a payment method**\
   In the **Payment method** step, pick a saved payment method. If you do not have one yet, click **Add new payment method** and follow the setup via **Continue to setup**.

   !["Auto-renewal" dialog for emerald.game at the "Payment method" step with the saved credit card highlighted (1) and the "Next" button (2)](images/04-auto-zahlungsmethode.en.webp)

3. **Check the review**\
   The **Review** step shows by how many years the domain is renewed each time, in which period the charge happens and the **Amount per renewal**.

   !["Auto-renewal" dialog at the "Review" step with the renewal by 1 year, the charge period, the highlighted "Amount per renewal" (1) and the "Activate" button (2)](images/05-auto-uebersicht.en.webp)

4. **Activate**\
   Click **Activate**. The row then shows **Active**.

Auto-renewal starts 30 days before the expiry date. If the payment fails, we try up to three times. If it still does not work, we switch auto-renewal off and you get a notification that your domain could not be renewed automatically. In that case, renew it yourself in time.

> [!NOTE]
> To learn how to add or remove payment methods, see [Manage payment methods](/tutorials/general/billing/manage-payment-methods).

### Switch auto-renewal off

Open the **Auto-renewal** dialog again and click **Deactivate auto-renewal** at the bottom. In the same dialog you can also switch the payment method and apply it with **Save changes**.

## Let your domain expire

There is no separate cancel button. If you do not want to keep a domain, switch auto-renewal off and do not renew it.

If a domain is not renewed three days before its expiry date and auto-renewal is off, we request its deletion at the registry. You can still renew it until the day before the expiry date. From the expiry day on this is no longer possible, and the dashboard shows the note **Renewal no longer possible**.

> [!WARNING]
> After expiry you can no longer change anything on the domain, including DNS records and nameservers. You only get it back through a paid restore while its deadline is running. After that it is permanently deleted.

> [!TIP]
> If your domain has already expired, continue with [Restore an expired domain](/tutorials/domains/restore-expired-domain). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
