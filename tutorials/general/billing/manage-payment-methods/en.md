---
slug: "manage-payment-methods"
language: "en"
title: "How to Save and Manage Your Payment Methods"
description: "Save payment methods as a mandate, set or delete your default and understand what happens after a chargeback"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Manage Payment Methods"
sort: 4
related: ["general/billing/renew-services", "general/billing/top-up-balance", "general/billing/order-a-server", "general/account/manage-profile-and-billing-details"]
---

A saved payment method is called a **Mandate** in the dashboard. It is your permission for us to charge a payment method such as PayPal, credit card or direct debit through our payment service provider, without you entering your details every time. You need a mandate for automatic renewal, and it makes paying for orders and top-ups faster.

> [!NOTE]
> Mandates belong to your personal account, not to a team. Other team members neither see nor use your payment methods.

## Open your payment methods

1. **Open your account**\
   Click your profile picture in the navigation bar and choose **Account**.

2. **Open payment methods**\
   In the sidebar, under **Payments**, click **Payment methods**. The **Saved payment methods** page opens with all your mandates.

Each card shows the type of payment method, for example **Credit Card**, **Direct Debit** or **PayPal**, plus the last digits of the card or the account and, for cards, the expiry date under **Valid until**. Your default mandate is listed first and highlighted.

## Save a new payment method

1. **Open the dialog**\
   Click **New mandate**. If you have not saved a payment method yet, the button is called **Add new mandate**. The **Create new mandate** dialog opens.

   !["Payment methods" section with a credit card as default mandate, a PayPal mandate and the "New mandate" button highlighted](images/01-neues-mandat-oeffnen.en.webp)

2. **Choose a payment method**\
   Choose the payment method you want to save. Below the selection you see whether a small verification amount is charged for it and how much it is.

   !["Create new mandate" dialog with PayPal selected as payment method (1), the note on the verification amount and the "Create mandate" button (2)](images/02-zahlungsart-waehlen.en.webp)

3. **Create the mandate**\
   Click **Create mandate**. A new window opens at the payment provider. Enter your payment details there and confirm.

4. **Wait for the confirmation**\
   The new mandate then appears in the list. While the payment provider is still checking it, it carries the label **Pending**.

We credit any verification amount to your balance. In your transactions it shows up as **Payment** with the note "Mandate verification, credited to your balance".

You can save up to 5 payment methods at a time, pending ones count too. Once you have 5, the page hides the **New mandate** button. Remove a payment method first to add a new one.

> [!TIP]
> When ordering, topping up or renewing, you can also create a new mandate right away via **Add payment method**. The setup then runs in a new tab and the new mandate is detected automatically.

## Set your default mandate

The default mandate is preselected when you pay and is charged for automatic renewals.

1. **Find the mandate**\
   On the **Saved payment methods** page, find the payment method you want to use as default.

2. **Set as default**\
   Click **Set as default** on this mandate.

   ![PayPal mandate with the buttons "Set as default" (1) and "Delete" (2)](images/03-als-standard-festlegen-oder-loeschen.en.webp)

The button only appears on confirmed mandates that can be charged without you. A mandate labeled **Checkout only** can only be chosen by you while paying. It "Cannot be used for automatic renewals" and therefore cannot become the default.

## Delete a payment method

1. **Start deleting**\
   Click **Delete** on the mandate you want to remove. The **Revoke mandate** dialog opens.

2. **Confirm**\
   Confirm with **Delete**. The mandate is revoked at the payment provider and disappears from the list.

> [!WARNING]
> If you delete your default mandate, you no longer have a default mandate. If another mandate remains, it does not become the default automatically: auto-renewal stays on but is only attempted using your balance. So set another mandate as default right away with **Set as default**. If no mandate that can be charged automatically is left afterwards (a **Checkout only** mandate does not count), we switch off automatic renewal for all servers and domains in the teams you own. Remember to renew manually in time, otherwise your servers expire.

## Keep an eye on automatic renewal

If you have the permission **Renew Servers & Domains** in the current team, the page shows the **Automatic renewal** section below your mandates. There you see all servers and domains of the team with **Status**, **Expiry date** and **Price**. With **Activate** you switch automatic renewal on, with **Manage** you change it.

If a suitable default mandate is missing, the page shows a warning such as **No default mandate set**. According to the hint, the renewal is then attempted using your balance. In that case, create a mandate and set it as default. Everything else about renewing is explained in [Renew Your Server](/tutorials/general/billing/renew-services).

## When a credit card is about to expire

If a saved credit card expires within the next 30 days, we remind you with the notification "Your payment method is expiring soon" in the dashboard and by email. This reminder exists only for credit cards and comes only once per card. In your notification settings it is called **Payment method expiring**.

So that later automatic renewals do not fail, save a new payment method in time, as described above under **New mandate**, and make it your default with **Set as default**. This way the automatic renewal of your servers and domains keeps working without interruption.

## What happens after a chargeback

A chargeback happens when your bank or payment provider takes back a payment you already made, for example after you dispute a direct debit. The money has then not reached us. According to the notifications in the dashboard, the following happens:

- You get the notification **Payment charged back** and an email.
- We may deduct the charged-back amount from your balance. Your balance can become negative as a result.
- Affected servers can be suspended until the chargeback is cleared up. The notification names which services are suspended.
- A renewal does not lift such a suspension, the server stays suspended until the chargeback is cleared up.
- As soon as everything is cleared up, we release everything again and you get the notification **Chargeback restriction lifted**.

> [!IMPORTANT]
> If the chargeback was a mistake, please contact our support via a [support ticket](/tutorials/general/create-support-ticket).

Independently of this, a payment method may not be available for your account. You then see, for example, "You cannot add a new payment method to your account right now. Please contact our support." Support helps you in this case too.

## Next steps

- [Renew Your Server](/tutorials/general/billing/renew-services) and set up automatic renewal
- [Manage Profile and Billing Details](/tutorials/general/account/manage-profile-and-billing-details)
- [Top Up Balance](/tutorials/general/billing/top-up-balance)
