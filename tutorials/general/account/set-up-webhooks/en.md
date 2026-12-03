---
slug: "set-up-webhooks"
language: "en"
title: "How to Set Up Webhooks for Your Account"
description: "Send events from your account automatically to Discord, Slack, Microsoft Teams, Telegram or your own server"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Set Up Webhooks"
sort: 9
related: ["general/account/manage-notifications", "general/account/manage-sessions-and-login-history", "general/create-support-ticket"]
---

With **webhooks**, we automatically send events from your account to an address of your choice, e.g. a new ticket reply or an expiring server straight into your Discord channel. A webhook is a web address (URL) that we send a message to whenever a matching event happens. You decide which events these are and in which format the message arrives.

> [!NOTE]
> Webhooks belong to your personal account, not to a team. You can create up to 50 webhooks. They work independently of your settings under **Notifications**.

## Open webhooks

1. **Open your account**\
   In the dashboard, click your profile picture at the top right and choose **Account**.

2. **Open webhooks**\
   In your account's sidebar, click **Webhooks** under **Activity**. Here you see all webhooks with **Name**, **URL**, **Format**, **Events**, **Status** and **Last triggered**.

## Create a webhook

1. **Start the wizard**\
   Click **Create webhook**. The **Create webhook** dialog opens with the steps **Connection**, **Events** and **Summary**.

   ![Empty webhook table "No webhooks yet" with the "Create webhook" button highlighted](images/01-webhook-erstellen.en.webp)

2. **Enter a name**\
   In the **Connection** step, enter a label under **Name** that helps you recognize the webhook later, e.g. "My server". The name can be up to 100 characters long.

   !["Create webhook" dialog at the "Connection" step with the name "My server" (1, step 2), the format "Generic JSON" (2, step 3) and an https URL (3, step 4)](images/02-webhook-verbindung.en.webp)

3. **Choose a format**\
   Under **Format**, choose where the message goes. The table below shows which format fits which target.

4. **Enter the URL**\
   Enter the target address under **URL**. We only accept addresses that start with `https://`. You create the webhook URL for Discord, Slack or Microsoft Teams in the respective application.

5. **Set a secret (optional)**\
   If you enter your own secret key under **Secret**, we sign every message with it. This lets your own server check that the message really comes from us. You do not need a secret for Discord, Slack, Teams or Telegram.

6. **Test the connection**\
   In the **Test connection** area, click **Send test**. We immediately send a test message to your URL and show you the result, e.g. "Test delivered successfully (HTTP 200)." Then click **Next**.

   !["Test connection" box in the "Create webhook" dialog with the "Send test" button (1) and the message "Test delivered successfully (HTTP 200)." below it](images/06-verbindung-testen.en.webp)

7. **Select events**\
   In the **Events** step, choose which events we notify you about. The events are grouped by area, e.g. **Servers**, **Domains** or **Support tickets**. Use the **Search events** field to find an event faster. You have to select at least one event. Then click **Next**.

   !["Create webhook" dialog at the "Events" step with the "Search events" field (1) and the expanded categories](images/07-events-auswaehlen.en.webp)

8. **Save the webhook**\
   Check your details in the **Summary** and click **Create**. The webhook is active right away.

> [!TIP]
> If you tick the top checkbox of an area, e.g. **All ticket events**, you receive every event of that area. This also covers events we add to that area later.

## Available formats

| Format | Use it for |
| ------ | ---------- |
| **Generic JSON** | Your own server or application. The message contains the fields `event`, `type`, `occurred_at`, `resource` and `data`. |
| **Discord** | A webhook in a Discord channel. |
| **Slack** | A webhook in Slack. |
| **Microsoft Teams** | A webhook in Microsoft Teams. |
| **Telegram** | A Telegram bot. Use `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/sendMessage?chat_id=<YOUR_CHAT_ID>` as the URL. |

For Discord, Slack, Teams and Telegram we format the message so it is easy to read, in the language of your dashboard.

## Available events

You see which events you can select in the **Events** step. Some examples:

| Area | Examples |
| ---- | -------- |
| **Servers** | **Server expiring**, **Server expired**, **Backup created** |
| **Domains** | **Domain expiring**, **Domain renewed** |
| **Payments** | **Payment received**, **Payment failed** |
| **Orders** | **Order completed**, **Order failed** |
| **Donations** | **Donation received** |
| **Affiliate program** | **Payout completed** |
| **Support tickets** | **New ticket reply**, **Ticket created** |
| **Teams** | **Team invitation received**, **New team member** |
| **Sign-in** | **New sign-in detected** |
| **Account** | **Password changed**, **Passkey added** |

## Test, edit or delete a webhook

Each row in the table has a menu (**…**) on the right with these actions:

| Action | Description |
| ------ | ----------- |
| **Test** | Sends a test message to the saved webhook. You see whether it arrived in your target, e.g. in the Discord channel. |
| **Edit** | Opens the **Edit webhook** dialog. You can change name, format, URL, secret and events, and turn the webhook off or on again with the **Active** switch. |
| **Delete** | Deletes the webhook after a confirmation. Your target no longer receives messages afterwards. |

For security reasons, we only show a saved URL shortened. If you leave the **URL** or **Secret** field empty while editing, the saved values are kept.

> [!NOTE]
> You can send up to 20 tests per hour and create, change or delete webhooks up to 30 times per hour.

## Verify the signature

If you set a **Secret**, every message contains the header `X-EmeraldHost-Signature` with the value `sha256=` followed by an HMAC-SHA256 signature. We calculate it over the unchanged content (body) of the message, using your secret as the key. Calculate the same signature on your server and compare both values. If they do not match, discard the message.

In addition, the header `X-EmeraldHost-Event` names the event, e.g. `ticket.new_reply`.

## When deliveries fail

Your target has to respond within 10 seconds with a status code in the `2xx` range. We do not follow redirects. If a delivery fails, we retry it a few times.

> [!WARNING]
> After 10 failed delivery attempts in a row, we disable the webhook automatically. We let you know with a notification. Check your URL, open the webhook with **Edit** and turn **Active** back on. This resets the failure counter.

> [!TIP]
> You decide which messages you also get by email or in the dashboard under [Manage notifications](/tutorials/general/account/manage-notifications). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
