---
slug: "understand-monitoring-warnings"
language: "en"
title: "How to Respond to a Resource Warning"
description: "Understand monitoring emails about CPU, memory, storage and traffic of your game server or root server and fix the cause"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Understand Resource Warnings"
sort: 3
related: ["gameserver/view-metrics", "gameserver/change-resources", "rootserver/dashboard/understand-traffic", "general/account/manage-notifications"]
---

We monitor the usage of your game servers and root servers. If a value stays at its limit for a longer time, you get a **monitoring alert** by email, e.g. with the subject "Memory at the limit: <server name>". This guide explains what the email says and how to find and fix the cause.

## Which values are monitored

| Metric | Game server | Root server |
| --- | --- | --- |
| **CPU** | Email | Email, the server can be suspended and you get a support ticket |
| **Memory** | Email | Email |
| **Storage** | Email | Email |
| **Outgoing traffic** | – | Email, the network is throttled |

- **No warning for short peaks:** For CPU, memory and storage, the usage over several days counts. For the outgoing traffic of a root server, the last hour counts.
- **One email per violation:** While a value stays above the limit, you get no further email about it until it has been back in the normal range.
- **Recipient:** The emails go to the owner of the team the server belongs to.

On a game server, we do not change anything on the server, the email is a heads-up for you. There are no such warnings for TeamSpeak servers.

## What the email says

The email starts with a sentence that names the metric and the period, e.g. that the memory was above the limit "on average" or "at times". Below it follows a summary:

| Row | Meaning |
| --- | --- |
| **Metric** | The affected value, e.g. Memory (RAM) |
| **Threshold** | The limit that was exceeded |
| **Average** or **Peak** | The measured value in the period |
| **Period** | From when to when it was measured |
| **Actions taken** | What we changed on your server. The row is missing if nothing was changed. |

After that comes a tip on what to check first. Depending on the usage, the email also contains a recommendation for your server. **Manage server** opens the dashboard of the server directly. If a support ticket was created, you also find the **View support ticket** button.

## Actions taken on root servers

For two warnings, the monitoring steps in on root servers itself:

- **CPU fully used for a long time**\
  Your server is suspended and we create a support ticket for you. The bell shows "Server suspended". Reply to the ticket, and we will look at the cause together with you and unsuspend the server.

  > [!WARNING]
  > When it is suspended, your server is stopped hard right away and can no longer be reached. Unsaved data can be lost. After it is unsuspended, the server stays off, so start it again in the **Overview**.

- **Very high outgoing traffic**\
  The network speed of your server is throttled. The bell shows "Network throttled". To learn when the throttle ends, see [Understand traffic](/tutorials/rootserver/dashboard/understand-traffic).

The monitoring does not lift a suspension by itself. Once we unsuspend your server after reviewing it, the bell shows "Server unsuspended". When a throttle ends, you see "Network throttling removed".

## When the values are back to normal

Once the value is back in the normal range, you get a second email with the subject "Monitoring violation resolved: <metric> on <server name>". It names the **Metric**, the time under **Resolved at** and, under **Actions taken**, everything that was lifted. For a suspension, this email arrives once we have unsuspended the server.

## Find and fix the cause

1. **Open the metrics**\
   Use **Manage server** to open the dashboard of the server and click **Metrics** in the left sidebar. Pick a time range that covers the **Period** from the email. To learn how to read the charts, see [View metrics](/tutorials/gameserver/view-metrics) for game servers and [Overview, start and stop](/tutorials/rootserver/dashboard/overview-and-power) for root servers.

2. **Check the cause**\
   On a game server, single plugins, mods or worlds often use more computing power or memory than needed. Check the **Console** for errors or warnings, see [Use the console](/tutorials/gameserver/use-console). On a root server, check which programs are using so much right now.

3. **Free up storage**\
   If storage is running low, delete old files or log files you no longer need. On a game server, you do this in the **File Manager**, see [Use the file manager](/tutorials/gameserver/use-file-browser).

4. **Adjust resources**\
   If it is still not enough, add more under **Change Resources**. For a game server, see [Change resources](/tutorials/gameserver/change-resources), and for more computing power also [Change performance class](/tutorials/gameserver/change-performance-class). For a root server, see [Change resources and book addons](/tutorials/rootserver/dashboard/change-resources-and-addons).

## Find emails again and settings

- **Email log**\
  You find all monitoring emails in your account in the **Email Log** under the **Monitoring** category. Learn more in [Sessions, login history and email log](/tutorials/general/account/manage-sessions-and-login-history).
- **Notifications**\
  In your notification settings, the two emails are called **Monitoring alert** and **Monitoring alert cleared**. To learn how to adjust them, see [Manage notifications](/tutorials/general/account/manage-notifications).
- **Webhooks**\
  If you want to see the warnings e.g. in your Discord channel, select the events **Resource threshold exceeded** and **Resource violation resolved** for your webhook, see [Set up webhooks](/tutorials/general/account/set-up-webhooks).

> [!TIP]
> If you cannot explain the usage, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard and include the server name from the email.
