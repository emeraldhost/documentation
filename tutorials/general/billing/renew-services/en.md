---
slug: "renew-services"
language: "en"
title: "How to Renew Your Server Manually or Automatically"
description: "Renew a game server, root server or TeamSpeak server once, or set up automatic renewal and turn it off again"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Renew Server"
sort: 7
related: ["general/billing/expiry-and-deletion", "general/billing/upgrade-or-downgrade", "general/billing/manage-payment-methods", "general/billing/top-up-balance"]
---

At EmeraldHost you pay in advance (prepaid): your server runs until its expiry date and is deactivated afterwards unless you renew it. With **Renew** you pay for a new runtime once. If you turn on **Auto-renewal**, we take care of it ourselves shortly before the expiry date. Both work the same way for game servers, root servers and TeamSpeak servers.

> [!NOTE]
> You renew domains in their own dashboard. To learn how, see [Renew a domain](/tutorials/domains/renew-domain).

## Prerequisites

- You are the owner of the team the server belongs to. Renewals cost money, so only the team owner may start them. Other members see the notice "Only the team owner can do this" in the dialog instead. Learn more in [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).
- The server is not a trial server. You do not renew a trial server, you convert it into a regular server. See [Start a free trial server and convert it](/tutorials/general/billing/trial-server).

## Check the expiry date

Open your server's dashboard. In the **Overview**, **Expires** in the **Server Information** box shows how long your server has left.

!["Server Information" box of a gameserver with the "Expires" row highlighted](images/01-ablaufdatum-pruefen.en.webp)

We also remind you with notifications before the expiry date. You choose which notifications you get in [Manage notifications](/tutorials/general/account/manage-notifications).

## Renew your server manually

You can reach the **Renew Server** dialog in two ways:

- In your server's dashboard, click **Renew** at the top.
- In the left sidebar, open the **Dashboard**, open the three-dot menu of your server and choose **Renew**.

1. **Open the dialog**\
   Open the **Renew Server** dialog in one of the two ways. You start in the **Runtime** step.

   ![Header bar of the gameserver management with the "Renew" button highlighted](images/02-verlaengern-oeffnen.en.webp)

2. **Choose a runtime**\
   Choose how many days you want to renew for. Your product's default runtime is preselected. Which runtimes exist depends on the product. If a longer runtime comes with a discount, it is shown as a percentage right next to it. If a renewal promotion is running, you see a notice with the details above the runtimes. Click **Next**.

   If your game server or TeamSpeak server has already expired, this step also shows the **Configuration** section below the runtimes with the card **Adjust the configuration before renewing**. With its switch off (how it is set when the dialog opens), you renew your server unchanged. If you click the card and turn the switch on, the **Configuration** step is added: there you choose the resources your server is reactivated with and see under **New monthly price** what your server costs per month afterwards. Change at least one resource there, or turn the card off again and renew unchanged. A larger configuration needs a minimum runtime. If the chosen runtime is shorter, the step shows a notice and you pick a longer runtime in the first step. The step also shows whether your balance covers the selection. You pay the rest in the next step.

   !["Renew Server" dialog at the "Runtime" step with the runtimes (1) and the "Next" button (2)](images/03-laufzeit-waehlen.en.webp)

3. **Choose a payment method**\
   In the **Payment Method** step you decide how to pay. With **Use your available balance for payment**, your balance is used first. If it is not enough, you pay the rest with a method from **Saved payment methods** or under **Select a payment method**. If the step says that we need your full name and address for the invoice, click **Complete payment data** and save your details. Only then can you continue. Click **Next**.

   !["Renew Server" dialog at the "Payment Method" step with the option "Use your available balance for payment" (1), the saved credit card under "Saved payment methods" (2) and the "Next" button (3)](images/04-zahlungsmethode-waehlen.en.webp)

4. **Check the summary**\
   The **Summary** step shows **Current Expiration**, **New Expiration**, the chosen payment method and the **Total**. The note "One-time payment, no automatic renewal" means this renewal does not turn on auto-renewal.

   !["Renew Server" dialog at the "Summary" step with the current and the new expiry date and the chosen payment method (1), the total below, and the "Renew" button (2)](images/05-uebersicht-pruefen.en.webp)

5. **Complete the renewal**\
   Click **Renew**. If you do not pay entirely with balance, we forward you to our payment provider. As soon as the payment arrives, the new expiry date applies.

> [!IMPORTANT]
> The new runtime is always added to the previous expiry date, even if your server has already expired. The days between expiry and renewal therefore count towards the new runtime. To learn what happens after expiry, see [What happens when a server expires?](/tutorials/general/billing/expiry-and-deletion).

If you left the checkout without paying, or a direct debit is still on its way, your server shows "Payment for your order not completed yet". To continue or cancel it, see [Resume or cancel an open payment](/tutorials/general/billing/resume-or-cancel-open-payment).

## Renewal promotions

If a renewal promotion is running for your product, you see it in three places in the **Renew Server** dialog:

- Above the runtimes there is a notice with the details of the promotion. If the promotion has an end date, a countdown runs there.
- Runtimes the promotion applies to carry their own badge.
- In the **Summary** step, an extra line appears below the price.

A promotion works in one of two ways:

| Line in the summary | What it does |
| --- | --- |
| **Promo discount** with a minus amount | The renewal gets cheaper. |
| **Bonus runtime** with "+… days" | The price stays the same, and you get extra days for free. They are already included in **New Expiration**. |

While a promotion is running, it can replace the usual discount for longer runtimes. The runtimes then show no percentage. If the promotion ends while the dialog is open, the notice and the badges disappear.

## Set up auto-renewal

With auto-renewal we renew your server ourselves shortly before it expires. This is how it works:

- **Runtime:** the server is always renewed for your product's default runtime.
- **Timing:** we make the first charge attempt a few days before the expiry date; if it fails, further attempts follow until shortly before the expiry date. If you turn it on after this period has started, we renew right away.
- **Payment:** we charge the team owner's default payment method at our payment provider (a so-called mandate). If there is none we may charge automatically, we renew using the team owner's balance, provided it covers the full amount.

1. **Open the dialog**\
   Open your server's **Overview**. As long as auto-renewal is off, the **Auto-renewal** box shows the status **Inactive** and "Your server will not renew automatically". Click the box. The **Auto-renewal** dialog opens.

   !["Auto-renewal" box on the overview with the status "Inactive"](images/07-automatische-verlaengerung-oeffnen.en.webp)

2. **Choose a payment method**\
   In the **Payment method** step, select a saved payment method. If you do not have a suitable one yet, click **Add new payment method** (without a saved payment method you see the selection right away), pick a method under **Pick a payment method** and click **Continue to setup**. The setup at the payment provider opens in a separate window. Allow pop-ups if your browser blocks it. Once it is confirmed, the dialog continues. The chosen payment method becomes your default payment method. We use it to renew all your servers and domains that have auto-renewal turned on.

   !["Auto-renewal" dialog at the "Payment method" step with the saved credit card selected (1), the "Add new payment method" button (2) and the "Next" button (3)](images/07-automatische-verlaengerung-zahlungsmethode.en.webp)

   > [!NOTE]
   > Depending on the payment method, a small verification amount is charged during setup. The dialog shows you the amount beforehand, and we credit it to your balance.

3. **Check the review**\
   The **Review** step shows the period in which you are charged, how many days the server is renewed for and the **Amount per renewal**.

   !["Auto-renewal" dialog at the "Review" step with the charge period, current and new expiry, the credit card as payment method, the "Amount per renewal" (1) and the "Activate" button (2)](images/08-automatische-verlaengerung-aktivieren.en.webp)

4. **Activate**\
   Click **Activate**. The box now shows **Active** and "Will renew with …" with the chosen payment method.

> [!WARNING]
> Auto-renewal cannot use cards you only saved while paying. In your list of payment methods they are marked **Checkout only**. Without a payment method for automatic charges you cannot activate auto-renewal. If your default mandate later is such a card, we only try to renew using your balance. Learn more in [Manage payment methods](/tutorials/general/billing/manage-payment-methods).

Auto-renewal is not available for trial servers or for servers that have already expired. If you transfer a server to another team, it is turned off.

## Change the payment method or turn off auto-renewal

1. **Open the dialog**\
   In your server's **Overview**, click the **Auto-renewal** box.

2. **Change the payment method**\
   Choose another payment method, check the **Review** and click **Save changes**. Only one payment method can be active for auto-renewal at a time. The chosen payment method becomes your default payment method. We use it to renew all your servers and domains that have auto-renewal turned on.

3. **Turn it off**\
   To stop auto-renewal, click **Deactivate auto-renewal** at the bottom left of the dialog. Your server then keeps running until its expiry date and is no longer renewed automatically.

You also find all servers and domains with auto-renewal in your account under **Payments** → **Payment methods** in the **Automatic renewal** section. There you turn it on per product with **Activate**. If it is already active, open it with **Manage** and turn it off there with **Deactivate auto-renewal**.

## If auto-renewal fails

If the charge does not work, we try two more times over the next days. If the last attempt fails as well, we turn off auto-renewal and send you an email with the subject "Your server … could not be renewed automatically". If your default payment method is a card that can only be used at checkout, you get this email after the first attempt already.

In that case, check your payment method and renew your server manually before the expiry date so it keeps running without interruption.

## Troubleshooting

| Message | What you can do |
| --- | --- |
| "Only the team owner can do this" | Ask the owner of the team to renew the server. |
| "You need a payment method to enable auto-renewal." | Add a payment method in the dialog and complete the setup at the payment provider. |
| "This runtime does not fit your product. Please choose a different runtime." | Close the dialog, open it again and choose one of the offered runtimes. |
| "A renewal with a new configuration is currently in progress for your server. You can renew again once it is done." | Wait until the running renewal is finished, or complete its open payment. |
| "Your server is switching class right now. Once the move is done, you can renew again." | Wait until the class switch is done, or complete or cancel its open payment. |

> [!TIP]
> If you want more or fewer resources before renewing, read [Change resources: upgrade and downgrade](/tutorials/general/billing/upgrade-or-downgrade). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
