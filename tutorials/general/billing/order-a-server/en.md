---
slug: "order-a-server"
language: "en"
title: "How to Order a Server at EmeraldHost"
description: "Order a game server, root server or TeamSpeak server: choose a package or your own configuration, location, runtime, team and payment method"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Order a Server"
sort: 1
related: ["general/billing/redeem-voucher", "general/billing/manage-payment-methods", "general/billing/resume-or-cancel-open-payment", "general/billing/trial-server"]
---

You order a game server, root server or TeamSpeak server directly on the product page. There you put your server together, check everything in the **Order Summary** and pay for the chosen runtime in advance (prepaid). This guide walks you through every step, no matter which product you order.

## Prerequisites

- An EmeraldHost account. Without signing in, the **Order Summary** shows a **Log in** button instead of the order button. To create an account, see [Create an Account and Sign In](/tutorials/general/account/create-account-and-sign-in).
- You can only order for teams you own. **Order for the Team** is a cost-causing permission that only the team owner holds. Other teams appear greyed out in the **Team** step.

## Choose a package or configure it yourself

For many products the product page first shows ready-made packages. The prices in the package overview are per month, the actual runtime is shown under each package name.

1. **Open the product page**\
   On emeraldhost.de, open the page of the product you want to order.

2. **Choose a package or your own configuration**\
   Click **Select package** on a package. The order form opens with the values of that package. If you want to set everything yourself, click **Customize now** on the **Individual** card.

   A package marked **Out of stock** cannot be ordered right now. **Most popular** marks the package that is chosen most often.

   !["MOST POPULAR" package card with 4 GB RAM for €6.00 for 30 days and the "Select package" button highlighted](images/02-paket-auswaehlen.en.webp)

Products without packages show the order form right away.

## Use the server advisor

For some game servers, the **Server Advisor** helps you find a suitable configuration. If it is available for your game, you see the **Help choosing** button above the package overview.

1. **Open the advisor**\
   Click **Help choosing**. The **Server Advisor** dialog opens.

2. **Choose the number of players**\
   In the **Players** step, choose how many players are online at the same time and click **Next**.

   !["Server Advisor" dialog at the "Players" step with the "5-15 players" card selected (1) and the "Next" button (2)](images/03-server-berater-spieleranzahl.en.webp)

3. **Choose your play style**\
   In the **Configuration** step, choose your play style. If the product offers the **Performance Booster**, you can also turn on **Turbo Performance** here when your server needs extra CPU power. Click **Next**.

   !["Server Advisor" dialog at the "Configuration" step with the play styles "Vanilla" (selected), "Plugins (Paper/Spigot)" and "Modpack (Forge/Fabric)" (1), the "Turbo Performance" switch under "Performance Booster" (2) and the "Next" button (3)](images/04-server-berater-spielstil.en.webp)

4. **Check the recommendation**\
   In the **Your Recommendation** step, **Your Setup** shows the recommended equipment, and the bottom of the dialog shows the price per month. Under **Optional Upgrades** you add further improvements with **Add**, for example more resources or a longer runtime, and take them out again with **Remove**. If no location has room for the recommendation right now, it shows "No location is currently available for this configuration."

   !["Server Advisor" dialog at the "Your Recommendation" step with the recommended setup under "Your Setup" for €6.00 per month (1), the "Optional Upgrades" with the "Add" button (2) and the "Apply configuration" button (3)](images/05-server-berater-empfehlung.en.webp)

5. **Apply the recommendation**\
   Click **Apply configuration**. The order form opens with the recommended values. You can still adjust everything there before you order.

## Choose a performance class

If a game server is offered in several performance classes, you choose the class right in the order form in the **Performance Booster** step. Each class sits on its own tile with its key data:

- **Recommended** marks the class we recommend to you.
- The bottom of the tile shows the class's **Surcharge**, or **None** if it costs nothing extra.
- A tile showing **No capacity right now** cannot be selected at the moment.

!["Performance Booster" step with the selected tile "Standard" (surcharge "None") (1) and below it the tile "Performance" with the "Recommended" badge and the surcharge "+ €6.00"](images/06-performance-klasse-waehlen.en.webp)

You can switch the class later in your server's dashboard. To learn how, see [Change the performance class](/tutorials/gameserver/change-performance-class).

## Configure your server

The order form consists of numbered steps. Which steps you see depends on the product.

1. **Set the resources**\
   In the first steps you set the equipment, for example memory or storage. The names and available values depend on the product. If there are several performance classes, you also choose the class in these first steps (see above). For root servers you also choose the operating system here and give the server a name.

   !["Memory" step with the slider set to 4 GB (1)](images/07-ressourcen-festlegen.en.webp)

2. **Choose SSH keys (root servers only)**\
   For root servers, choose in the **SSH Keys** step which keys you will use to log in later. With **Create new SSH key** you add one right away.

   !["SSH Keys" step of a rootserver with the existing key "Laptop" and the "Create new SSH key" button (1)](images/08-ssh-schluessel-waehlen.en.webp)

3. **Choose a location**\
   In the **Location** step you decide in which data center your server runs. The closer it is to you, the lower your ping, which is the delay of the connection. **Check ping** measures your ping to each location. **Recommended for your region** shows the location closest to you. This hint only appears when there are several locations to choose from.

   !["Location" step with the location Cologne in Germany selected (1)](images/09-standort-waehlen.en.webp)

4. **Choose a runtime**\
   In the **Runtime** step you choose how long you pay for in advance. Longer runtimes are often cheaper, each tile shows its discount.

   !["Runtime" step with the runtimes from 10 to 730 days and their discounts (1), 30 days selected](images/10-laufzeit-waehlen.en.webp)

5. **Book addons (optional)**\
   In the **Addons** step you upgrade your server right at checkout. You can pick one addon per category and change it later in your server's dashboard.

6. **Continue to payment**\
   Check your selection and the **Total price** in the **Order Summary**. Then click **Select payment method**.

   !["Order Summary" with Minecraft Java Edition, Standard, 4 GB memory, 20 GB storage, 30 days runtime and location Cologne, the total price €6.00 (1) and the "Select payment method" button (2)](images/11-bestelluebersicht-pruefen.en.webp)

> [!NOTE]
> If a location is not available for your selection, you see "The selected location is currently not available for this configuration." Choose another location or change the equipment.

## Choose a payment method and team

1. **Check your balance**\
   If you have balance on your account, **Use your available balance for payment** is usually already switched on and your balance is used first. Switch it off if you do not want to use it. If it does not cover the full amount, you pay the rest with another payment method. For more, see [Top Up Balance](/tutorials/general/billing/top-up-balance).

2. **Choose a payment method**\
   Pick a payment method under **Select a payment method**. The form shows which payment methods are offered. If you have already saved a payment method, you find it under **Saved payment methods**. With **Add payment method** you save a new one, the setup runs in a new tab.

   !["Payment method" step with the option "Use your available balance for payment" and the current balance (1), the payment methods credit card and PayPal (2) and, under "Saved payment methods", the saved credit card and the "Add payment method" button (3)](images/12-zahlungsmethode-waehlen.en.webp)

3. **Choose a team**\
   In the **Team** step you decide which team the server belongs to. Members of this team get access according to their role, see [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions). A greyed-out team shows the hint "You do not have permission to place orders for this team."

   !["Team" step with your own teams, the team "Pixelschmiede Community" selected (1)](images/13-team-waehlen.en.webp)

If you want to change something in the configuration, click **Change configuration** in the **Order Summary**.

## Enter a voucher

If you have a voucher code, click **Do you have a voucher?** in the **Order Summary**, enter the code and click **Apply**. What can happen there is explained in [Redeem a Voucher](/tutorials/general/billing/redeem-voucher).

## Complete the order

1. **Complete your payment data (if needed)**\
   For a payment above €250 and for some payment methods, for example Klarna or Billie, the invoice needs your full name and address. If these details are missing, the **Order Summary** shows the **Complete payment data** button. Enter your details in the **Payment Data** dialog and click **Submit payment data**.

   !["Payment Data" dialog with first name Max, last name Mustermann, country Germany and the entered address Musterstraße 1, 12345 Musterstadt (1) and the "Submit payment data" button (2)](images/14-zahlungsdaten-vervollstaendigen.en.webp)

2. **Tick the confirmation**\
   Below the total price it says: "I expressly request that performance of the service begins immediately. I acknowledge that my right of withdrawal ceases upon complete performance of the contract." Tick the box there, otherwise the order button stays disabled. The **right of withdrawal** link in this text leads to our legal pages.

   !["Order Summary" at the payment step with the confirmation for the immediate start of the service ticked (1) and the "Order with costs" button (2), below it "Change configuration"](images/15-bestaetigen-und-bestellen.en.webp)

3. **Order with costs**\
   Click **Order with costs**. Depending on the payment method we forward you to the payment provider. You complete the payment there and then return to EmeraldHost.

4. **Wait for your server**\
   As soon as the payment has arrived, we set up your server. It appears in your dashboard with the status **Setting up** until it is ready.

> [!WARNING]
> If you cancel the payment at the payment provider or close the window, your server is not set up. Your dashboard then lists it with the hint **Payment open**. How to continue the payment or cancel the order is explained in [Resume or Cancel an Open Payment](/tutorials/general/billing/resume-or-cancel-open-payment).

## Pre-orders

Some products are marked **Pre-order**, for example when a game has not been released yet or a product is sold out right now. The order button is then called **Pre-order with costs**. According to the hint in the order summary, your runtime only starts once the server is ready.

If a product cannot be ordered at all yet, the product page carries the label **Coming soon** and shows the **Get the launch alert** box: enter your email address there and click **Remind me**, and you get an email as soon as the server can be ordered.

## Common messages

| Message | Meaning |
| --- | --- |
| "Please select a location." | Nothing is selected in the **Location** step yet. |
| "No location is currently available for this configuration." | No location has room for your equipment right now. Change the equipment or try again later. |
| "You can only select one add-on from this category." | Only one addon per category is possible. |
| "This product is currently not available." | The product cannot be ordered right now. |
| "Your order could not be completed for security reasons. Please contact support." | The order was stopped for security reasons. Contact support. |
| "The price just changed. Please review your order and submit it again." | The price has changed since it was displayed, for example because a promotion started or ended. Check the new total price and order again. |

## Next steps

- [Manage Payment Methods](/tutorials/general/billing/manage-payment-methods), so you pay faster and can use automatic renewal
- [Renew Your Server](/tutorials/general/billing/renew-services) before the runtime ends
- [Download Invoices and Receipts](/tutorials/general/billing/download-invoices)

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
