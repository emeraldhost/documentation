---
slug: "receive-donations"
language: "en"
title: "How to Receive Donations for Your Server"
description: "Turn on your personal donation page, link it to your server and use received donations as balance"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Receive Donations"
sort: 13
related: ["general/billing/renew-services", "general/billing/gift-cards", "general/billing/top-up-balance", "general/account/set-up-webhooks"]
---

With your **donation page**, your community can support you directly, e.g. to keep your game server running. Every account has exactly one such public page. Donations arrive as balance on your account, and you can use it to pay for your server's renewal, for example.

> [!NOTE]
> Your donation page is turned off at first. As long as it is disabled, nobody can donate to you.

## Turn on your donation page

1. **Open donations**\
   In the dashboard, click **Donations** in the left sidebar.

2. **Turn the page on**\
   At the top right of the **Donations** page header, turn on the **Donation page** switch. You see the message "Donation page enabled".

   ![Header of the "Donations" page with the "Donation page" switch highlighted](images/02-spendenseite-aktivieren.en.webp)

3. **Share the link**\
   The **Your donation page** box shows the address of your donation page. Copy it with the copy icon in the field and share it with your community, e.g. on Discord. Click **Open** to view the page yourself.

   !["Your donation page" box with the link of the donation page highlighted and the "Open" button next to it](images/03-spendenseite-link-teilen.en.webp)

The address of your donation page contains your username, e.g. `https://emeraldhost.de/donate/<username>`. If the name is already taken, we add a few random characters. You cannot change the link yourself. If you need a different link, open a [support ticket](/tutorials/general/create-support-ticket).

## Customize your donation page

1. **Open the settings**\
   Under **Donations**, click **Settings**.

2. **Set a display name**\
   Under **Display name**, enter the name shown on your donation page, e.g. the name of your community. It can be up to 64 characters long. If you leave the field empty, we show your username.

3. **Link a server**\
   Under **Linked server**, choose one of your servers. It appears on your donation page as **Supported server**. You can link servers from every team you own.

   ![Donation page settings with the display name (1), the linked server "Pixelschmiede Survival" (2), the three switches for connection address, leaderboard and recent donations and the "Save" button (3)](images/05-spendenseite-gestalten.en.webp)

4. **Choose the content**\
   Use the switches to decide what visitors see:
   - **Show connection address** displays the address of your linked server. This only works with a linked server.
   - **Show leaderboard** displays the top supporters of the last 180 days.
   - **Show recent donations** displays the most recently received donations with name and message.

5. **Save**\
   Click **Save**. You see the message "Settings saved".

> [!WARNING]
> If the linked server is deleted, expires or is transferred, or you no longer own its team, it disappears from your donation page. The settings then show a notice. Choose another server or save without one.

## How your community donates

On your donation page, supporters choose an amount between €1 and €250. They can also, optionally:

- enter a name under **Your display name (optional)**, which is shown publicly on the leaderboard and in recent donations. Without a name, they donate anonymously.
- write you a message of up to 200 characters under **Message (optional)**.

They pay with a payment method or, if they are signed in, with **Donate from balance**. Anyone donating without an EmeraldHost account enters their email address and billing address. We create an account for them, which they can activate via a link sent by email. The link is valid for 7 days.

You find the process step by step from your supporters' point of view in [Donate to a server](/tutorials/general/billing/donate-to-a-server).

> [!NOTE]
> Only the **donatable balance** can be donated from balance. Balance from gift codes, balance credited by us, start credit, promotion credit and commissions from the affiliate program do not count. You cannot donate to yourself.

## Where the money goes

As soon as the payment is confirmed, we add the amount to your **balance**. A donation from balance arrives right away. You get the notification "Donation received", and the booking appears in your transactions under **Invoices** with the type **Donation**.

The balance sits on your personal account, not in a team. You use it like any other balance, e.g. for orders or the [renewal of your servers](/tutorials/general/billing/renew-services).

## View donations and statistics

On the **Donations** page you see:

- **Received**, **Donated** and **Average per donation**
- the **History** with your most recently received and sent donations, each with **Direction**, **Name**, **Message**, **Amount**, **Date** and status (**Completed**, **Pending** or **Failed**)

Under **Statistics** you find the **Received donations per month** chart for the last 12 months and your **Top supporters** by total amount donated. Only completed donations count there.

## If your donation page was disabled

If you see the notice "Your donation page has been disabled", our support team has turned the page off temporarily. In that case, open a [support ticket](/tutorials/general/create-support-ticket) if you have questions or want the page turned back on.

> [!TIP]
> With a [webhook](/tutorials/general/account/set-up-webhooks) and the **Donation received** event, every new donation shows up right in your Discord channel.
