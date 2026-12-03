---
slug: "expiry-and-deletion"
language: "en"
title: "What Happens When Your Server Expires?"
description: "Understand expiry, the reactivation period and final deletion, and renew an expired server unchanged or with a new configuration"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Expiry and Deletion"
sort: 9
related: ["general/billing/renew-services", "general/billing/upgrade-or-downgrade", "general/billing/trial-server", "domains/restore-expired-domain"]
---

If you do not renew your server in time, it expires. It is then deactivated, but kept for a while so you can bring it back with all its data. This time is called the **Reactivation period**. Only after that do we delete it permanently. Here you learn how this works and how to rescue an expired server.

> [!TIP]
> To avoid getting there in the first place, you can turn on auto-renewal. To learn how, see [Renew your server](/tutorials/general/billing/renew-services).

## The process at a glance

| Point in time | What happens |
| --- | --- |
| Before the expiry date | We remind you of the expiry several times. You can renew at any time. |
| On the expiry date | Your server gets the status **Expired** and is deactivated. The management features are locked, renewing still works. |
| Reactivation period | 7 days for regular servers, 3 days for trial servers. During this time you bring your server back with a renewal. We remind you several times before the deletion. |
| After the reactivation period | Your server is permanently deleted and disappears from your dashboard. |

You choose which reminders you get in [Manage notifications](/tutorials/general/account/manage-notifications).

## How to recognize an expired server

- In your **Dashboard**, the server is covered by the notice "Final deletion: … left" with the sentence "Renew now to keep your data." and the **Renew** button. In the table view the server shows "Deletion: … left".
- The status shows **Expired**: "The server has expired and is no longer available."
- When you open the server's dashboard, the **Renew Server** dialog opens by itself. At the top it says "Your server has expired", when it expired and how much time you have left to reactivate it. As long as the server is expired, this dialog cannot be closed.

![Tile of an expired gameserver on the dashboard highlighted with the notice "Final deletion: … left" and the "Renew" button](images/01-abgelaufener-server-im-dashboard.en.webp)

> [!NOTE]
> If you are not the team owner, the dialog shows "Only the team owner can do this". Ask the owner of the team to renew the server in that case.

## Renew an expired server unchanged

1. **Open the dialog**\
   Open your server's dashboard. The **Renew Server** dialog appears automatically. Alternatively, click **Renew** on the server in the **Dashboard**.

2. **Choose a runtime**\
   Choose the runtime you want in the **Runtime** step. For a game server or TeamSpeak server, the card **Adjust the configuration before renewing** sits below it in the **Configuration** section. Leave its switch off, which is how it is set when the dialog opens. Click **Next**.

3. **Pay**\
   In the **Payment Method** step, choose whether to pay with balance or a payment method, check the **Summary** and click **Renew**.

4. **Wait until the server is active again**\
   As soon as the payment arrives, we lift the deactivation automatically and your server is available again.

> [!IMPORTANT]
> The new runtime does not start on the day you renew but on the old expiry date. The days your server was expired therefore count towards the new runtime. It is better to renew before the expiry date.

If your server stays in the status **Suspended** after the renewal, there is a reason other than the expiry, for example an open chargeback of a payment. In that case our support helps you via a [support ticket](/tutorials/general/create-support-ticket).

## Renew with a new configuration

If the previous price was too high for you or you need more power, you can reactivate an expired **game server** or **TeamSpeak server** with different resources right while renewing. This works on the server page and just the same in the dialog from the **Dashboard**. Root servers do not have this option: renew them unchanged and adjust the resources afterwards, see [Change resources: upgrade and downgrade](/tutorials/general/billing/upgrade-or-downgrade).

1. **Turn on the configuration switch**\
   In the **Renew Server** dialog, choose the runtime you want in the **Runtime** step. Below it, in the **Configuration** section, click the card **Adjust the configuration before renewing** so that its switch is on. This adds the **Configuration** step. If you open the dialog from the **Dashboard**, the card appears after a short moment. Click **Next**.

   !["Renew Server" dialog of an expired gameserver at the "Runtime" step with the switched-on card "Adjust the configuration before renewing" in the "Configuration" section (1) and the "Next" button (2) highlighted](images/02-konfiguration-vor-dem-verlaengern-anpassen.en.webp)

2. **Choose the resources**\
   In the new **Configuration** step you set the resources your server is reactivated with. You get the same options as in **Change Resources**, just without the performance class. **New monthly price** shows the new price with the previous one below it. A notice tells you whether your balance covers this selection. Click **Next**.

3. **Pay**\
   In the **Payment Method** step, choose how to pay.

4. **Check the summary and renew**\
   The **Summary** shows under **New configuration** which values change, plus the old and new monthly price. Click **Renew**.

After the payment, we reactivate your server with the new configuration and the new expiry date in one step. From then on, the new monthly price also applies to all further renewals and to auto-renewal.

| Notice in the dialog | What you can do |
| --- | --- |
| "Change at least one resource or renew your server unchanged." | Change a value, or go back to the **Runtime** step and turn off **Adjust the configuration before renewing**. |
| "A larger configuration needs a runtime of at least … days. Pick a longer runtime in the first step." | Go back to the **Runtime** step and choose a longer runtime. |
| Notice about an open payment | An order for your server is still unpaid. Continue the payment right in the dialog or cancel the order, see [Resume or cancel an open payment](/tutorials/general/billing/resume-or-cancel-open-payment). |
| "The new configuration could not be set up on your server. …" | Your server stays expired and unchanged, our support has been informed. You can renew it again at any time. |

The same limits as in **Change Resources** apply when reducing: you cannot lower the storage or the slots for backups, databases and instances below what your server currently uses.

## Final deletion

> [!CAUTION]
> If the reactivation period ends without a renewal, your server is permanently deleted. After that it can no longer be renewed or brought back in the dashboard. If you want to let a server run out, first save all data you want to keep, for example via an [SFTP connection](/tutorials/gameserver/establish-sftp-connection).

Trial servers have their own, shorter reactivation period. To learn how to keep a trial server before it is deleted, see [Start a free trial server and convert it](/tutorials/general/billing/trial-server). Domains have their own process, see [Restore an expired domain](/tutorials/domains/restore-expired-domain).

> [!TIP]
> If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
