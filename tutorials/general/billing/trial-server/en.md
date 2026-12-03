---
slug: "trial-server"
language: "en"
title: "How to Start a Free Trial Server and Convert It"
description: "Try a game server for free, know the limits of a trial server and convert it into a regular server with all its data"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Start and Convert a Trial Server"
sort: 11
related: ["general/billing/order-a-server", "general/billing/expiry-and-deletion", "general/billing/renew-services", "gameserver/establish-sftp-connection"]
---

With a **trial server** you try out a game server for free for a limited trial time, without entering any payment details. The trial ends by itself and costs nothing. If you like the server, you convert it into a regular server, and your worlds and settings stay as they are.

## Prerequisites

- You have an EmeraldHost account and are signed in. To learn how, see [Create an account and sign in](/tutorials/general/account/create-account-and-sign-in).
- Your e-mail address is confirmed. You can start the trial before that, but you can only manage the server in the dashboard once the address is confirmed.
- You start the trial server in a team you own, for example your own team. Other teams cannot be selected.
- Trial servers are only available for game servers.

## Start a trial server

1. **Open the page**\
   Open the [Try a game server for free](https://emeraldhost.de/en/free-game-server-trial) page and choose your game. Alternatively, click **Try for free** on a game's page.

2. **Check the free slots**\
   The display "… of … slots free" shows how many trial servers are available right now. If all of them are taken, it says "Every trial server is taken right now. As soon as one frees up you can start."

3. **Choose the location and team**\
   Choose the location your server should run in and the team. The package is fixed for the trial. You can move some sliders up to a limit, other settings are fixed ("This setting is fixed during the trial. Once the server is yours, you decide.").

4. **Start the trial**\
   The **Order Summary** shows the length of the trial time. The platform of your trial server is listed there as "Mid-range". You only choose it yourself when you convert the server, under **Performance Booster**, where the tiles are called "Standard" and "Performance". Click **Try for free**. If you are not signed in, it says **Log in** instead.

   ![Order summary of a trial server with the platform "Mid-range", a 24 hour trial, total price €0.00 instead of €6.00 and the "Try for free" button highlighted](images/04-test-starten.en.webp)

5. **Open the server**\
   You see "Your trial server is being set up. You will find it in your overview shortly." Then open the **Dashboard** in the left sidebar, where your trial server appears.

> [!NOTE]
> The number of trial servers is limited per account and per network. The page tells you directly when your next trial is possible. Trial servers also cannot be started over VPN, proxy or datacenter connections while this block is active.

| Message | Meaning |
| --- | --- |
| "You already have a trial server running. …" | You can start the next one only once your running trial ends. |
| "You tested this game recently. A new trial is available from …" | A waiting period applies to this game. You can try another game. |
| "You have used up your trial server quota. Your next trial is available from …" | Your account has used all its trials for now. |
| "Too many trial servers were started from your network recently. …" | If you share your connection, for example in a flatshare, our support team unblocks you on request. |
| "Trial servers cannot be started over VPN, proxy or datacenter connections. …" | Switch to your regular home or mobile network. |

## What a trial server does not include

A trial server runs on the same hardware as a paid server. Some features are locked, though, and carry the notice "Not included in a trial server":

| Locked | Available after converting |
| --- | --- |
| Backups and scheduled backups | Yes |
| Instances and game switching | Yes |
| Addons | Yes |
| Changing resources | Yes |
| Renewing and auto-renewal | Yes |
| Transferring the server to another team | Yes |

## When the trial time ends

During the trial, your server shows the notice "Your trial server has … left" at the top. When the trial time ends, we stop the server automatically. The notice then reads "Your trial time is over".

After that we keep your trial server for 3 more days. In the dashboard, the server is covered by the notice "Your trial time is over" with the time left until deletion and the **Convert now** button; the table view shows "Trial server deletion: … left". During this time you can still convert it. After that we permanently delete it with all its data. This does not cost you anything, and there is nothing to cancel.

## Convert a trial server into a regular server

You open the **Convert trial server** dialog in several ways:

- In your trial server's dashboard, click **Convert now** at the top.
- In the **Dashboard**, open the three-dot menu of your trial server and choose **Convert now**.
- If the trial time is already over, the dialog opens by itself when you open the server's dashboard.

1. **Choose the setup**\
   In the **Setup** step, choose how your server should be equipped, and the **Location** below. You cannot pick less storage than your files currently take up. Click **Next**.

   !["Convert trial server" dialog at the "Setup" step with the step list on the left and the selected tile "Standard" (surcharge "None") under "Performance Booster" (1), next to it "Performance" with a surcharge of + €6.00](images/06-ausstattung-waehlen.en.webp)

2. **Choose the term**\
   In the **Term** step, choose how long your server should run. The paid term starts as soon as your server is converted. Click **Next**.

   !["Convert trial server" dialog at the "Term" step with the terms from 10 to 730 days and the selected term "30 days" (1), at the bottom the "Next" button (2)](images/07-laufzeit-waehlen.en.webp)

3. **Pay**\
   If you have a voucher code, click **Do you have a voucher?** in the **Payment method** step, enter it and click **Apply**. Then choose whether to pay with balance or a payment method. If the step says that we need your full name and address for the invoice, click **Complete payment data** and save your details. Only then can you continue. Click **Next**.

   !["Convert trial server" dialog at the "Payment method" step with the "Do you have a voucher?" link, balance, credit card and PayPal and the selected saved credit card (1), at the bottom the "Next" button (2)](images/08-zahlungsmethode-waehlen.en.webp)

4. **Check the overview**\
   The **Overview** shows your selection, the future expiry date under **Then runs until** and the **Total**. Tick the confirmation below the overview, otherwise the button stays locked. The linked [withdrawal](https://emeraldhost.de/en/legal/withdrawal) page explains what it means.

   !["Convert trial server" dialog at the "Overview" step, scrolled down: "Then runs until" and the saved credit card, the "Your server moves in the process" notice, the total of €6.00 (1), the ticked confirmation about the right of withdrawal (2) and the enabled "Convert now" button (3)](images/09-uebersicht-pruefen.en.webp)

5. **Convert**\
   Click **Convert now**. If you do not pay entirely with balance, we forward you to our payment provider.

> [!IMPORTANT]
> **Your server moves in the process**\
> When converting, we move your server with all its files to another host system. It is briefly offline during that time. Afterwards it has a new address (IP and port), and your SFTP login details are new as well. Give your players the new address from the dashboard and enter the new login details in your SFTP program, see [Establish an SFTP connection](/tutorials/gameserver/establish-sftp-connection).

Only the owner of the team the trial server belongs to may convert it. Other members see "Only the team owner can do this" in the dialog.

If the conversion does not work, we credit the amount you paid to your balance and take care of it. Your server then shows "We are taking care of your conversion and will get back to you." Your data stays in place in the meantime, and you cannot start a new conversion during that time.

After converting, your server is a regular game server. To learn how to renew it later, see [Renew your server](/tutorials/general/billing/renew-services).

> [!TIP]
> If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
