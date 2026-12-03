---
slug: "understand-traffic"
language: "en"
title: "How Traffic Volume and Throttling Work on Your Root Server"
description: "Understand the monthly traffic volume of your root server: display, notifications, throttling and the monthly reset"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "rootserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Understand Traffic"
sort: 8
related: ["rootserver/dashboard/change-resources-and-addons", "rootserver/dashboard/overview-and-power", "general/account/manage-notifications", "rootserver/tips-troubleshooting/create-pcap-file"]
---

**Traffic** is the amount of data your root server receives and sends over the internet. Your package includes a monthly traffic volume. This guide explains where you see the usage, when you are notified and what happens once the volume is used up.

## View the usage

1. **Open the dashboard**\
   Open your root server's dashboard. You land on the **Overview**.

2. **Check the resource usage**\
   In the **Resource Usage** box, the **Traffic** row shows the usage of the current month followed by your monthly volume in TB.

   !["Resource Usage" box with the "Traffic" row highlighted: 412.37 GB of 20 TB used in the current month](images/01-traffic-verbrauch.en.webp)

The **Traffic** row only appears if your package includes a traffic volume. Even without this row, a standard volume applies to your server, and reaching it also leads to throttling.

This is how usage is counted:

- **Incoming and outgoing together.** Every amount of data your server receives or sends counts towards the volume.
- **Per calendar month.** Counting starts on the 1st of the month. On the 1st of every month, the count starts again at zero.
- **Updated every 5 minutes.** The value in the overview is therefore never accurate to the second.

> [!NOTE]
> The **Metrics** page shows in the **Network traffic** card how fast data is flowing right now, in MiB/s. That is a speed, not an amount. For your volume, only the value in the **Traffic** row of the overview counts.

## Notifications

At certain shares of your volume you get a notification in the dashboard, at 80 %, 90 % and 100 % also an email:

| Usage | Notification in the dashboard | Email |
| --- | --- | --- |
| 50 % | "Traffic Usage: 50%" | no |
| 80 % | "Traffic Usage: 80%" | yes |
| 90 % | "Traffic Warning: 90%" | yes |
| 95 % | "Traffic Warning: 95%" | no |
| 100 % | "Traffic Limit Reached" | yes |

The notifications go to the owner of the team the server belongs to. If you cross several levels at once, you only get one notification for the highest level, with an email if one of the skipped levels triggers an email. To learn which notifications you receive in general, see [Manage notifications](/tutorials/general/account/manage-notifications).

## Throttling at 100 %

Once your volume is used up, your server's network speed is throttled to 10 Mbit/s. Your server stays reachable and keeps running, but data flows much more slowly.

The throttling ends automatically:

- **at the start of the next month**, when the count starts again at zero on the 1st, or
- **as soon as your volume is larger than your usage**, e.g. after you booked more traffic. This is detected at the next update, i.e. within about 5 minutes.

> [!WARNING]
> The "Traffic Limit Reached" message recommends purchasing additional traffic. Whether and how you can book more traffic for your server depends on your package, see the next section. If there is no option there, the throttling ends when the month changes.

## Book more traffic

You get more volume in two ways, if your package offers them:

- **Change Resources**\
  Open **Change Resources** in the header. If your package offers a traffic setting there, you can increase the volume.
- **Addons**\
  Open the **Actions** dropdown and choose **Addons**, if the entry is shown. Traffic may be bookable there as an addon.

More traffic costs extra. You see the price and the amount due today in the dialog before you confirm.

A change of the traffic volume is accounting only: your server is not restarted for it. To learn how to change resources and book addons, see [Change resources and book addons](/tutorials/rootserver/dashboard/change-resources-and-addons).

## Throttling at very high outgoing traffic

Independently of your volume, very high outgoing traffic is monitored as well. If it stays very high for an hour, close to your server's network connection, your network can also be throttled to 10 Mbit/s. Short peaks do not trigger this. You get an email about it. If your monthly usage is below 100 %, this throttling is lifted again at the next update. To learn what this email says, see [Respond to a resource warning](/tutorials/general/understand-monitoring-warnings).

If you have unusually high traffic you cannot explain, check which programs on your server are sending data. You can record the traffic in a PCAP file, see [Create a PCAP file](/tutorials/rootserver/tips-troubleshooting/create-pcap-file).

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard and include the server ID.
