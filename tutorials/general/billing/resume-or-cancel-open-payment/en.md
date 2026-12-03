---
slug: "resume-or-cancel-open-payment"
language: "en"
title: "How to Resume an Open Payment or Cancel the Order"
description: "Continue an order marked Payment open, pay with your balance or another payment method, or cancel it"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Resume Open Payment"
sort: 5
related: ["general/billing/order-a-server", "general/billing/top-up-balance", "general/billing/renew-services", "general/billing/download-invoices"]
---

If you leave the payment provider before the payment is complete, for example with PayPal's back button, your order stays on hold. It is only carried out once the money has reached us. Until then the dashboard shows the hint **Payment open** with buttons to continue the payment or cancel the order.

## When a payment stays open

An open payment can happen with these orders:

- new server order
- renewal
- changing resources
- managing addons
- switching instances
- class switch of a game server
- converting a trial server

Automatic renewals are not affected, they run without a payment page. Domain orders also have their own flow.

A payment can also still be on its way, for example a direct debit. The hint then says "Your payment is being processed. Your order is carried out as soon as it has arrived." In that case you do not need to do anything.

## Where you find the hint

- **New order:** In the dashboard, the new server shows the hint **Payment open** instead of **Setting up** in the tile or list view. In the tile view the buttons are right below it. The list view has no buttons, switch to the tile view.
- **Class switch:** The **Switch class** dialog shows the hint with the buttons too.
- **Game server:** In the server's dashboard, the hint "Payment for your order not completed yet" appears at the top. For a class switch it reads "Payment for the class switch not completed yet".
- **Expired server:** The renewal dialog shows the same hint if an earlier renewal is still waiting for its payment.

## Continue the payment

1. **Continue**\
   Click **Continue payment** in the hint. If the payment is still open at the payment provider, we send you back there.

   ![Tile of a new Minecraft order on the dashboard with the "Payment open" tag, below it the buttons "Continue payment" and "Cancel order" (1)](images/01-zahlung-fortsetzen.en.webp)

2. **Complete the payment**\
   Complete the payment at the payment provider. Your order is then carried out.

If the payment can no longer be continued, you see "This payment can no longer be continued." Depending on the situation, the hint then offers you the following ways.

## Pay with your balance

The hint only shows this button after **Continue payment** was no longer possible and your balance covers the price.

1. **Pay with balance**\
   Click **Pay with balance**. The **Pay with your balance?** dialog opens with the amount we take and your balance afterwards.

   !["Payment for your order not completed yet" notice with "This payment can no longer be continued." and the "Pay with balance" button (1), next to it "Choose another payment method" and "Cancel order"](images/02-mit-guthaben-bezahlen.en.webp)

2. **Confirm**\
   Confirm with **Pay with balance**. The order is carried out right away and the open payment is cancelled. If it still arrives, it is added to your account as balance.

   !["Pay with your balance?" dialog with the amount of €12.00 that is charged and the remaining balance of €35.56, below it the "Pay with balance" button (1)](images/03-guthaben-bestaetigen.en.webp)

If your balance is not enough, you see "Your balance does not cover this order." How to top up is explained in [Top Up Balance](/tutorials/general/billing/top-up-balance).

## Choose another payment method

This button also only appears after **Continue payment** was no longer possible, and only if the old payment can still be closed.

1. **Choose another payment method**\
   Click **Choose another payment method**. We close the old payment and forward you to a new payment page for the same order.

   !["Payment for your order not completed yet" notice with "This payment can no longer be continued. Choose another payment method …" and the "Choose another payment method" button (1), next to it "Cancel order"](images/04-andere-zahlart-waehlen.en.webp)

2. **Pay again**\
   Pay there with another payment method. The price of your order stays the same.

If the first payment is still being processed by the payment provider, it cannot be replaced. Then you can pay with your balance, wait for the first payment or cancel the order.

## Cancel the order

1. **Start cancelling**\
   Click **Cancel order** in the hint. For a class switch the button is called **Cancel switch**. The **Cancel the order?** dialog opens (for a class switch **Cancel the class switch?**).

2. **Confirm**\
   Confirm with **Cancel order** or **Cancel switch**. With **Back** you keep the order. If you cancel a class switch, your server stays in its current class.

   !["Cancel the order?" dialog with the note that the order will not be carried out, the buttons "Back" and "Cancel order" (1)](images/05-bestellung-abbrechen.en.webp)

> [!WARNING]
> A cancelled order cannot be restored. If you want the server after all, you order again. If you did complete the payment shortly before, the amount is added to your account as balance, but the order is still not carried out.

## Who can use the buttons

You only see the buttons if you have the team permission for the respective flow:

| Flow | Permission |
| --- | --- |
| New order | **Order for the Team** |
| Renewal | **Renew Servers & Domains** |
| Changing resources, class switch, converting a trial server | **Change Resources** |
| Managing addons | **Manage Addons** |
| Switching instances | **Game Instances** |

These permissions are among the cost-causing rights that only the team owner holds. In addition, only the team member whose account the order runs through can use **Pay with balance**, because their balance is charged.

## Common messages

| Message | Meaning |
| --- | --- |
| "Payment cancelled, the order was not carried out." | You cancelled the payment at the payment provider. Nothing was carried out. |
| "The order was cancelled." | You cancelled the order yourself. |
| "Your payment has already arrived, the order is being carried out." | The payment has arrived in the meantime, you do not need to do anything. |
| "The payment cannot be opened right now. Please try again in a moment." | The payment provider cannot be reached right now. Try again shortly. |
| "Something on this server is being changed right now. Try again in a few seconds." | Another change is running on the server. Wait a moment. |

> [!NOTE]
> While a payment is open for your server, you cannot renew it with a changed configuration. Complete or cancel the payment, then you can continue.

## Next steps

- [Order a Server](/tutorials/general/billing/order-a-server)
- [Top Up Balance](/tutorials/general/billing/top-up-balance)
- [Download Invoices and Receipts](/tutorials/general/billing/download-invoices)

If money was taken but the order is not carried out, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
