---
slug: "renew-server"
language: "en"
title: "How to Renew Your Game Server"
description: "Renew a game server manually or set up automatic renewal"
tags: []
date: "2026-10-20"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Renew Server"
sort: 21
related: ["general/billing/renew-services", "general/billing/expiry-and-deletion", "gameserver/change-performance-class", "gameserver/use-instances", "gameserver/set-up-scheduled-tasks"]
---

To keep your game server running, renew its runtime in time. You can do this either manually with the **Renew** button or automatically, so you no longer have to keep track of the expiry date. You find all details on payment, auto-renewal and special cases in the detailed guide [Renew your server](/tutorials/general/billing/renew-services).

## Check the Runtime

Open your server's dashboard. In the **Overview**, **Expires** in the **Server Information** box shows how long your server has left, e.g. "in 4 days".

## Available Durations

You see which runtimes are available for your server in the **Renew Server** dialog. If a longer runtime comes with a discount, it is shown as a percentage right next to it.

## Renew Your Server Manually

1. **Open the renewal**\
   Open your server's dashboard and click **Renew** at the top. The **Renew Server** dialog opens.

   ![Top bar of the gameserver management with the "Renew" button highlighted](images/01-verlaengern-oeffnen.en.webp)

2. **Choose a duration**\
   In the **Runtime** step, choose how long you want to renew your server. Your game's default runtime is preselected. At the bottom you see the **Total** for the selected duration.

   !["Renew Server" dialog at the "Runtime" step with the runtimes from 10 to 730 days and their discounts (1), 30 days preselected, and the total amount at the bottom center (2)](images/02-laufzeit-waehlen.en.webp)

3. **Choose a payment method**\
   In the **Payment Method** step, choose how you want to pay.

4. **Check the summary**\
   Check your selection and the **Total** in the **Summary** step and click **Renew**.

> [!IMPORTANT]
> The new runtime is added to the previous expiry date, even if your server has already expired. To learn what happens to an expired server and how to renew it with a new configuration, see [What happens when a server expires?](/tutorials/general/billing/expiry-and-deletion).

> [!NOTE]
> To switch to the Performance class, your server needs at least 14 days of remaining runtime. If the remaining runtime is shorter, renew your server first. Learn more in [Change Performance Class](/tutorials/gameserver/change-performance-class).

## Set Up Automatic Renewal

With automatic renewal, your server is renewed automatically for its default runtime shortly before it expires. For this you store a payment method, which is kept securely with our payment provider and charged shortly before expiry. Only the team owner can set it up.

1. **Open auto-renewal**\
   Open your server's **Overview**. As long as your server is not renewed automatically, the **Auto-renewal** box shows "Your server will not renew automatically" and the status **Inactive**. Click this box to open the **Auto-renewal** dialog.

   !["Server Information" card with the "Auto-renewal" box highlighted: "Your server will not renew automatically" and the status "Inactive"](images/03-automatische-verlaengerung-oeffnen.en.webp)

2. **Choose a payment method**\
   In the **Payment method** step, pick a saved payment method or add a new one with **Add new payment method**. The dialog shows you which payment methods are available to you.

3. **Start the setup**\
   For a new payment method, click **Continue to setup** and confirm it at the payment provider. The dialog then continues with the **Review**.

4. **Activate**\
   Check the charge period and the **Amount per renewal** in the **Review** and click **Activate**.

   !["Auto-renewal" dialog at the "Review" step with the charge period, current and new expiry, the credit card as payment method, the "Amount per renewal" (1) and the "Activate" button (2)](images/04-automatische-verlaengerung-aktivieren.en.webp)

> [!NOTE]
> Depending on the payment method, a verification amount of up to €1.00 is charged. We credit this amount to your balance.
