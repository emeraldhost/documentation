---
slug: "download-invoices"
language: "en"
title: "How to Download Invoices and Receipts"
description: "Find your transactions in the dashboard, view or download invoices and receipts as PDF and keep your billing data complete"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Download Invoices"
sort: 6
related: ["general/account/manage-profile-and-billing-details", "general/billing/top-up-balance", "general/billing/manage-payment-methods", "general/billing/cancel-and-refund"]
---

All payments, orders and credits of your account are listed on the **Transactions** page. There you download invoices and receipts as PDF or open them right in your browser. A transaction is any movement on your account, for example a payment, an order or a credit.

> [!NOTE]
> Transactions belong to your personal account, not to a team. You only see your own transactions, even if you ordered for a team.

## Open your transactions

1. **Open the page**\
   In the dashboard, click **Invoices** in the left sidebar. The **Transactions** page opens.

2. **Choose a year**\
   The list always shows a whole year, starting with the current one. With the year selection to the right above the table you switch to another year in which you have transactions.

   !["Transactions" page with the year selector (1) and the search field (2) highlighted above the table with the columns ID, Date, Type, Amount and Status](images/02-transaktionen-jahr-und-suche.en.webp)

3. **Search for a transaction**\
   The search field finds a transaction by ID, date, type, amount or status. The search applies to the selected year.

For each transaction the table shows the columns **ID**, **Date**, **Type**, **Amount** and **Status**.

## Download an invoice or receipt

1. **Open the menu**\
   Click the menu (**⋮**) on the right of the transaction's row.

2. **Choose the document**\
   Choose **View invoice** or **View receipt** to open the PDF in a new tab. With **Download Invoice** or **Download Receipt** you save it directly.

   ![Row of a paid €50.00 payment with its menu (⋮) open and the "View invoice" entry highlighted](images/05-rechnung-ansehen-oder-herunterladen.en.webp)

The files are called `invoice-<ID>.pdf` for invoices and `receipt-<ID>.pdf` for receipts, each with the transaction's ID.

| Document | When it is offered |
| --- | --- |
| Invoice | As soon as an invoice has been created for the transaction. Invoices exist for payments we have received. |
| Receipt | For every paid or completed transaction. We generate the **Transaction Receipt** automatically each time you open it. |

If a transaction has neither an invoice nor a receipt, for example because it is still **Open**, its row has no menu.

> [!NOTE]
> We create invoices automatically after a payment has reached us. This can take a moment. If **View invoice** does not show up right after the payment, check again a little later.

## Keep your billing data complete

Your invoices show the details from your **Billing data**. You find it via your profile picture → **Account** and then in the sidebar under **Payments** → **Billing data**. How to edit it is explained in [Manage Profile and Billing Details](/tutorials/general/account/manage-profile-and-billing-details).

For a payment above €250 and for some payment methods, for example Klarna or Billie, the invoice must contain your full name and address. If these details are missing, we ask you for them before paying with the **Complete payment data** button. Without them such a payment cannot be started.

> [!TIP]
> Ideally, fill in your billing data completely before your first order. Then you do not need to add anything while paying.

## Transaction types

| Type | Meaning |
| --- | --- |
| **Payment** | Money that has reached us, for example a top-up or an order paid at the payment provider |
| **Order** | An order, renewal or change you paid for |
| **Order Refund** | An order that was refunded |
| **Payment Refund** | A payment that was refunded |
| **Gift Card** | A redeemed gift code from a gift card |
| **Promotion** | Bonus balance, for example from a credit promotion |
| **Donation** | A donation you sent or received |
| **Affiliate** | A credit from the partner program |
| **Start credit** | Balance you received when signing up through a partner |
| **Credit (Admin)** / **Debit (Admin)** | A credit or debit made by our team |

A **Payment** with the note "Mandate verification, credited to your balance" is the small amount that was charged when you saved a payment method and credited to your balance.

## Status

| Status | Meaning |
| --- | --- |
| **Open** | The payment was started but not completed yet. |
| **Pending** | The payment or booking is still being processed. |
| **Authorized** | The payment is approved at the payment provider but not completed yet. |
| **Paid** | The payment has arrived. |
| **Completed** | The booking is done, for example an order paid with balance. |
| **Canceled** | The payment was cancelled. |
| **Expired** | The payment was not completed in time. |
| **Failed** | The payment or booking did not work. |
| **Refunded** | The amount was refunded. |

## Next steps

- [Manage Profile and Billing Details](/tutorials/general/account/manage-profile-and-billing-details)
- [Top Up Balance](/tutorials/general/billing/top-up-balance)
- [Cancellation and Refunds](/tutorials/general/billing/cancel-and-refund)

If an invoice is still missing after a while, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
