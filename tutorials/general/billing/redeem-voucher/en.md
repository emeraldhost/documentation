---
slug: "redeem-voucher"
language: "en"
title: "How to Redeem a Voucher Code for a Discount"
description: "Where to enter a voucher code for a discount, what it applies to and what the common error messages mean"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Redeem a Voucher"
sort: 2
related: ["general/billing/order-a-server", "general/billing/gift-cards", "general/billing/upgrade-or-downgrade", "general/secure-new-customer-discount"]
---

A voucher code gives you a discount on an order. You enter it while paying via **Do you have a voucher?**, and the discount then shows up right in the **Order Summary**. Here you learn where this works and why a code can be refused.

> [!IMPORTANT]
> **Discount code or gift code?**\
> There are two kinds of codes. A discount code lowers the price of an order and is entered while ordering, which is what this guide is about. A 17-character code from a purchased gift card, on the other hand, is balance. You redeem it in the menu under your profile picture via **Redeem Gift Card**. How that works is explained in [Gift Cards](/tutorials/general/billing/gift-cards).

## Where you can enter a voucher code

| Where | Field |
| --- | --- |
| New server order | **Do you have a voucher?** in the **Order Summary** |
| New domain order | **Do you have a voucher?** in the domain's order summary |
| **Change resources** | **Do you have a voucher code?** in the **Payment** step |
| **Switch class** (game server) | **Do you have a voucher code?** in the dialog |
| Converting a trial server | **Do you have a voucher?** in the **Payment method** step |

A renewal has no voucher field. Whether a code applies to a certain order is set by the code itself, for example only for certain products, only for new customers or only during a certain period.

## Redeem a voucher code on an order

1. **Prepare your order**\
   Put your server together on the product page. How to do that is explained in [Order a Server](/tutorials/general/billing/order-a-server).

2. **Open the voucher field**\
   Click **Do you have a voucher?** in the **Order Summary**.

3. **Enter the code**\
   Enter your code in the input field that shows **Voucher code** in grey while it is empty, and click **Apply** next to it.

   ![Order summary with the voucher field open: the input with the code MUSTERCODE entered and the "Apply" button next to it are highlighted (1)](images/03-gutscheincode-eingeben.en.webp)

4. **Check the discount**\
   If the code is valid, the order summary shows the **Subtotal**, the **Discount** and the new **Total price**. Continue with your order as usual.

> [!TIP]
> Hover over the info icon next to **Discount**. It tells you whether the discount applies to the entire runtime ("Discount is valid for the entire runtime.") or only to the first runtime. In the second case you also see what the runtime costs afterwards.

## Redeem a voucher code when changing resources

1. **Open the dialog**\
   Open your server's dashboard and then the **Change resources** dialog.

2. **Go to payment**\
   Set the new equipment and go to the **Payment** step.

3. **Enter the code**\
   Click **Do you have a voucher code?**, enter the code and click **Apply**.

A voucher code only applies to a paid upgrade. For a downgrade or a change without extra cost you see "You can only redeem a voucher code when you pay something." If you choose **Pay with runtime**, the voucher field disappears and an entered code is removed. For more on changing resources, see [Upgrade or Downgrade](/tutorials/general/billing/upgrade-or-downgrade).

## Campaigns and mystery discount

- **Campaign**\
  When a promotion is running, its discount is applied automatically. The order summary then shows **Campaign** with the note **applied automatically**. Only one discount applies per order: if the campaign is cheaper than your code, you see "The campaign is cheaper. Your code … is not used."

- **Mystery discount**\
  Some codes draw a random discount. After you apply it, a short animation reveals your value, which then appears on a card below the voucher field. The value is drawn once per account and does not change when you reload the page. You need to be signed in for this, otherwise you see "Sign in to draw your discount".

## Personal discount when leaving the page

If you are not signed in, we show you an offer during some promotions when you are about to leave the page. The window appears at most once per visit. Under **Your personal code** there is a discount code that is only valid for a short time, next to it "Valid for another …" with the remaining time.

- **Copy** copies the code.
- The button in the window puts the code straight into your open order. If you open the offer again afterwards, it says "The discount is already in your order summary."
- If you close the window, a small reminder **Your exclusive discount** with the remaining time stays on screen. Clicking it opens the offer again.
- In the **Order Summary** you see next to the discount how long it is still valid ("Valid for another …").
- If the time runs out before you order, you see "Your campaign discount has expired". The discount is dropped and the price in the order summary is updated.

For some promotions the window shows a fixed **Promo code** without an expiry time instead of a personal code.

## If a code is refused

| Message | Meaning |
| --- | --- |
| "The given voucher code is invalid." | The code does not exist, has expired or does not apply to this product or your account, for example because it is meant for new customers only. Check the spelling. |
| **Maximum number of uses reached** | You have already redeemed the code as often as it allows. |
| "This voucher is valid from …" | The code is only valid from the time shown. Try again then. |
| "This voucher replaces the term discount and would make your order more expensive. You pay less without it." | The code replaces the discount for the longer runtime. Order without the code. |
| **First order only** | This campaign discount only applies to your first order. |
| **Discount already redeemed** | You have already used this campaign discount. |
| "This voucher code is already on an order whose payment is still open. Please complete that payment first." | The code is attached to an order that has not been paid yet. Complete or cancel it, see [Resume or Cancel an Open Payment](/tutorials/general/billing/resume-or-cancel-open-payment). |
| "This voucher code does not apply to this change." | In **Change resources**: the code does not exist, has expired or does not apply to resource changes. Check the spelling. |

## Next steps

- [Order a Server](/tutorials/general/billing/order-a-server)
- [Give a Gift Card and Redeem a Gift Code](/tutorials/general/billing/gift-cards)
- [Top Up Balance](/tutorials/general/billing/top-up-balance)

If a code does not work although it is spelled correctly, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
