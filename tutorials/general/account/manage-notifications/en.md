---
slug: "manage-notifications"
language: "en"
title: "How to Set Up Your Notifications"
description: "Decide which messages arrive by email and in the dashboard, use the bell and understand maintenance and incident notices"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Manage Notifications"
sort: 8
related: ["general/account/dashboard-overview", "general/account/set-up-webhooks", "general/account/manage-sessions-and-login-history", "general/billing/expiry-and-deletion"]
---

Under **Notifications** you decide what we inform you about by email and what you only see in the dashboard. This guide also shows you how to use the bell in the dashboard and where to find announcements about maintenance and incidents.

## Where notifications arrive

Every notification can reach you in two ways:

| Channel | Where you see it |
| --- | --- |
| **Email** | In your inbox. Good for anything you should react to. |
| **Dashboard** | Under the bell at the top right of the dashboard. You read it on your next visit. |

Some messages are always delivered and cannot be switched off, e.g. about sign-in and account security (password changed, two-factor sign-in enabled or disabled, session ended), confirming your email address, account deletion, or missing billing details for an automatic renewal. You recognize them by the lock in the matching area.

## Open the notification settings

1. **Open your account**\
   Click your avatar at the top right and select **Account**.

2. **Choose Notifications**\
   In your account sidebar, click **Notifications** under **Activity**.

At the top, the **Your setup** box shows how many messages are switched on by email and in the dashboard, and how many are always delivered.

> [!NOTE]
> There is no save button. The dashboard saves every change automatically. If that fails, you see "The setting could not be saved. Please try again."

## Choose a preset

For most people a **Preset** is enough. Click one of the three cards:

!["Preset" section with the three cards "Recommended" (active), "Important only" and "Everything" highlighted](images/01-voreinstellung-waehlen.en.webp)

| Preset | What you get |
| --- | --- |
| **Recommended** | Our default. Emails about runtime, payments and support. Backups, server actions and domain technicalities only in the dashboard. |
| **Important only** | Emails only when something expires, fails or needs your action. You see everything else in the dashboard. |
| **Everything** | Every message by email as well, including backups, reinstalls and confirmations. |

With all three presets, every message is switched on in the dashboard. If you then change single switches, **Custom selection** appears above the cards. **Reset to recommended** in the **Your setup** box takes you back to the default at any time.

## Adjust single areas

Under **Areas** all messages are sorted into five groups: **Servers**, **Domains**, **Orders & payments**, **Support & teams** and **Account & security**.

1. **Switch a whole area**\
   Each area row has one switch for **Email** and one for **Dashboard**. They switch all messages of that area on or off at once for that channel.

   ![Collapsed "Servers" area under Areas with the Email and Dashboard columns: highlighted are the switch for Email (1) and for Dashboard (2), both for step 1, and the expand arrow (3) for step 2](images/01-bereich-schalten.en.webp)

2. **Expand an area**\
   Click the area's name or the arrow next to it. The single messages appear, sorted into subgroups such as **Runtime & setup** or **Backups**. When the page opens, the first area, **Servers**, is already expanded. Only one area is expanded at a time.

3. **Switch a single message**\
   Switch **Email** and **Dashboard** on or off separately for each message.

A few examples you may want to switch on on purpose:

- **Server expiring**: a notice before one of your servers expires.
- **Backup failed**: a backup could not be created.
- **Schedule failed**: a scheduled task could not be run.
- **New sign-in detected**: someone signed in from a new device.

Here is where you find some further messages:

| Message | Area → subgroup | When it arrives |
| --- | --- | --- |
| **Payment method expiring** | **Orders & payments** → **Payment methods** | Before a saved payment method expires, see [Manage payment methods](/tutorials/general/billing/manage-payment-methods). |
| **Birthday gift** and **Birthday gift expiring** | **Orders & payments** → **Vouchers & rewards** | When we give you a birthday gift and before it expires. |
| **Monitoring alert**, **Monitoring alert cleared** and **Traffic limit reached** | **Servers** → **Usage & recommendations** | When a server exceeds a monitoring threshold, is back within it, or was throttled because of high traffic. |

You later find emails about monitoring alerts in the **Email Log** under the **Monitoring** category. How the Email Log works is explained in [Check sessions and sign-in history](/tutorials/general/account/manage-sessions-and-login-history).

> [!WARNING]
> If you switch off notices such as **Server expiring** or **Domain expiring** by email, you only see them in the dashboard. If a server expires without you noticing, it can be deleted after a while. So keep these messages on by email. More on this under [Expiry and deletion](/tutorials/general/billing/expiry-and-deletion).

> [!TIP]
> If you also want to receive messages in Discord, Slack, Microsoft Teams or Telegram, set up a webhook. You can find out how under [Set up webhooks](/tutorials/general/account/set-up-webhooks).

## Use the bell

New notifications briefly pop up as a notice in the dashboard and end up under the bell at the top right. A click on the bell opens two tabs:

![Open bell at the top right with the tabs "Notifications" and "News" highlighted (1), below them unread entries such as an expiring server, on the right the "Mark all as read" icon and at the bottom the "View All" button](images/02-glocke-tabs.en.webp)

- **Notifications**: messages about your servers, domains, payments, tickets and your account.
- **News**: announcements from us, e.g. about maintenance and incidents.

**Mark all as read** marks all messages of a tab as read.

### View all notifications

In the **Notifications** tab, click **View all**. The **User Notifications** page opens with all messages of one year.

- Use the select field on the right to change the year.
- Use the **Search...** field to filter by title, resource, team or the user who triggered it.
- The table shows **Title**, **Resource**, **Triggered by** and **Date**.

## Announcements, maintenance and incidents

We announce important news, scheduled maintenance and incidents in the **News** tab and as banners at the top of the dashboard pages. If an announcement concerns a specific server, you also see it in that server's dashboard.

Maintenance goes through several stages, e.g. **Scheduled maintenance**, **Maintenance in progress** and **Maintenance completed**. For an incident the notice reads **Incident on your host system**, and **Incident resolved** once it is fixed.

1. **Open the details**\
   Click a banner or an announcement in the **News** tab. The details show the **Time window**, **Affected servers** and the **History** of the announcement.

2. **Open the status page**\
   **View status page** takes you to our status page at <https://status.emeraldhost.de/>.

3. **Hide banners**\
   You can close some banners with the X (**Dismiss announcement**). If there are more announcements than space, open the others via **+… more**.

> [!NOTE]
> During maintenance, actions on the affected servers are briefly locked. If you hover over a locked button, you see "Maintenance is currently in progress, actions are temporarily unavailable."

### View all announcements

In the **News** tab, click **View all**. The **News and announcements** page shows all announcements for your account, including older and already ended ones. You can filter them by **Type** (**News**, **Status**, **Game update**), by **Severity** (**Info**, **Warning**, **Critical**) or with **Unread only**.

We inform you about new announcements with the **New announcement** message in the dashboard only, not by email. If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
