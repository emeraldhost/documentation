---
slug: "cancel-and-refund"
language: "en"
title: "How to Cancel a Server and Request a Refund"
description: "Let a server run out, request a refund via support, find the withdrawal form and recognize refunds in the dashboard"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Cancel and Refund"
sort: 10
related: ["general/billing/renew-services", "general/billing/expiry-and-deletion", "general/billing/download-invoices", "general/create-support-ticket"]
---

At EmeraldHost you pay in advance (prepaid). That is why there is no cancel button: a server runs until its expiry date and then ends by itself, as long as you do not renew it. Here you learn how to let a server run out, how to request a refund and where to find the **Withdraw from contract** form.

> [!NOTE]
> The legal conditions are in our [terms and conditions](https://emeraldhost.de/en/legal/terms-and-conditions) and on the [withdrawal](https://emeraldhost.de/en/legal/withdrawal) page. This guide only explains where to click in the dashboard.

## Let a server run out

To stop your server from continuing, make sure it is not renewed automatically.

1. **Check auto-renewal**\
   Open your server's dashboard. In the **Overview**, the **Auto-renewal** box shows whether it is **Active** or **Inactive**. If it says **Inactive**, you do not need to do anything else.

   !["Automatic renewal" box on the overview of a server with the status "Active"](images/01-automatische-verlaengerung-pruefen.webp)

2. **Turn off auto-renewal**\
   If it is **Active**, click the box and then **Deactivate auto-renewal** at the bottom left of the dialog. You see "Auto-renewal disabled".

   !["Automatic renewal" dialog with the "Disable automatic renewal" button at the bottom left highlighted](images/02-automatische-verlaengerung-deaktivieren.webp)

3. **Let the server run**\
   Your server keeps running normally until its expiry date. After that it is deactivated, and after the reactivation period it is permanently deleted.

Only the team owner may turn auto-renewal on and off. You also find all products with auto-renewal in your account under **Payments** → **Payment methods** in the **Automatic renewal** section, where you turn it off with **Deactivate**.

> [!WARNING]
> After the reactivation period we permanently delete the server with all its data. Save everything you want to keep beforehand. To learn exactly how this works, see [What happens when a server expires?](/tutorials/general/billing/expiry-and-deletion).

If you want to keep the server but pay less, you can lower its resources instead. We then credit the difference for the remaining runtime to your balance, see [Change resources: upgrade and downgrade](/tutorials/general/billing/upgrade-or-downgrade).

## Request a refund

There is no button in the dashboard to start a refund yourself. Refunds are handled by our support team.

1. **Open a support ticket**\
   Open a support ticket in the dashboard. To learn how, see [Create a support ticket](/tutorials/general/create-support-ticket).

2. **Name the server and your request**\
   Name the server concerned and describe which payment you want back. You find the payment in the left sidebar under **Invoices** on the **Transactions** page, see [Download invoices](/tutorials/general/billing/download-invoices).

3. **Wait for the reply**\
   Our support team checks your request and gets back to you in the ticket.

You do not need to cancel trial servers or have them refunded. The trial is free and ends by itself, see [Start a free trial server and convert it](/tutorials/general/billing/trial-server).

## Withdraw from a contract

There is a separate online form for a withdrawal. Whether a withdrawal applies to you is explained in the withdrawal information at the top of the same page.

1. **Open the page**\
   Open the [withdrawal](https://emeraldhost.de/en/legal/withdrawal) page. At the very bottom you find the **Withdraw from contract** form.

2. **Sign in (optional)**\
   If you are signed in, **Name** and **E-mail address** are filled in already, and you pick one of your services directly under **Contract**. Without signing in, you enter your name and e-mail address yourself and describe the contract under **Contract reference**. If your contract is not in the list, choose **Other contract or not listed**.

3. **Complete the details**\
   Under **Ordered on**, select the date of the order. Under **Message** you can optionally add further notes.

4. **Send it**\
   Click **Send withdrawal**. You see "Withdrawal received". Your withdrawal is forwarded to our support team. The form does not trigger an automatic refund.

## Recognize refunds in the dashboard

When our support team has started a refund, you see it in several places:

| Where | What you see |
| --- | --- |
| Notifications | "Refund being processed" and then "Refund completed" |
| **Transactions** page | A row of the type **Order Refund** or **Payment Refund**, and the original payment with the status **Refunded** |
| Your balance | The part we credit to your balance instead of paying it back to your payment method |

What happens to the server depends on which order was refunded:

| Refunded order | Result |
| --- | --- |
| New order of a server or conversion of a trial server | The server is deleted with all its data. |
| Renewal | The expiry date is set back by the refunded runtime. |
| Addon booking | The refunded addons are removed. |

## Charge a payment back at your bank

If you charge a payment back at your bank or payment provider, you get the notification "Payment charged back". We may deduct the charged-back amount from your balance, which can then go negative. We may suspend affected services until this is resolved. If the chargeback was a mistake, get in touch via a [support ticket](/tutorials/general/create-support-ticket).

> [!TIP]
> If something does not work or you have questions about a payment, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
