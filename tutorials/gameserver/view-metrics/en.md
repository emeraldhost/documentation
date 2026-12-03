---
slug: "view-metrics"
language: "en"
title: "How to View the Metrics of Your Game Server"
description: "Analyze CPU, RAM, storage, players and network traffic of your game server over time"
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
short_title: "View Metrics"
sort: 17
related: ["gameserver/change-resources", "gameserver/change-performance-class", "gameserver/server-overview-and-power", "gameserver/set-up-scheduled-tasks"]
---

In your server's dashboard, **Metrics** shows charts of your game server's usage. There you can see how heavily the CPU, memory and storage are used, how many players were online and how much data your server receives and sends. This helps you spot bottlenecks and decide whether your server needs more resources.

> [!NOTE]
> To view the metrics, you need the **Metrics** permission in your team. Without it, the entry in the sidebar is grayed out.

## Open the metrics

1. **Open the dashboard**\
   Open your server's dashboard.

2. **Select Metrics**\
   Click **Metrics** in the left sidebar. Next to the title you see which time range is currently displayed, e.g. "Last 7 days".

If your server has not collected values for long enough yet, a chart shows "Not enough data yet". As soon as there are enough measurements, the chart appears there.

## Choose a time range and values

Use the buttons **Hour** to **Year** to choose which time range the charts show. **Week** is selected when you open the page.

![Header of the "Metrics" page with "Last 7 days", the buttons Hour to Year with "Week" selected (1) and Ø, Max and Min with "Max" selected (2)](images/01-zeitraum-und-werte.en.webp)

| Button | Time range |
| ------ | ---------- |
| **Hour** | Last hour |
| **Day** | Last 24 hours |
| **Week** | Last 7 days |
| **Month** | Last 30 days |
| **Year** | Last 12 months |

With the buttons **Ø**, **Max** and **Min**, you choose which value the charts display. **Max** is selected when you open the page.

- **Ø:** the average
- **Max:** the highest value
- **Min:** the lowest value

**Min** is not available for the **Hour** time range. If you switch to it while **Min** is active, the charts show the average.

> [!TIP]
> The average shows your normal usage. With **Max** you can spot short peaks that disappear in the average, e.g. when many players are online at the same time.

## The charts

Below the title of the CPU, memory, storage and player charts you also see the average (Ø), minimum (Min) and maximum (Max) for the selected time range. If your server was at the limit in that range, it shows instead how often and for how long in total, e.g. "At the limit 2 times in the last 7 days • 4 hrs 22 min in total".

| Chart | What it shows |
| ----- | ------------- |
| **Computing power (CPU)** | How much computing power your server used. 100 % means everything it may use. |
| **Memory (RAM)** | How much memory your server used, in gigabytes (GB) |
| **Storage** | How much storage your files take up, in gigabytes (GB) |
| **Players online** | How many players were on your server |
| **Network traffic** | How much data your server receives (**Incoming**) and sends (**Outgoing**), in MiB/s |

The **Players online** chart only appears for games whose player count can be queried.

## "At the limit" markers

For the time ranges **Day**, **Week** and **Month**, the charts mark the moments when your server reached its limits:

- **Computing power (CPU):** Colored, numbered areas with the legend **At the limit** show when your server used almost all of its computing power for a longer time. A note below the chart explains exactly what "At the limit" means.
- **Memory (RAM):** Marked areas show when the memory was full.
- **Storage:** An area shows since when your storage has been almost full. Its label names the threshold in percent.
- **Players online:** Dashed lines mark the moments when the CPU was at the limit. This shows you how many players were online at that time.

!["Computing power (CPU)" chart of the last 7 days with the line "At the limit 2 times in the last 7 days", the total time, two numbered areas shaded orange and the highlighted legend with the "At the limit" entry](images/02-cpu-am-limit.en.webp)

Hover over a marker to see the time, duration and further details. On a smartphone, tap the numbered marker instead.

## Interpret the metrics

The charts help you trace problems to their cause:

- **Memory constantly at the limit:** If your server lags or crashes while RAM usage is close to the maximum, your server probably needs more memory. A faster class does not change this.
- **High CPU usage:** If the computing power is often fully used, e.g. when many players are online, a faster class can help.
- **Storage almost full:** If the used storage keeps growing, delete files you no longer need or expand the storage.
- **Compare players and usage:** Compare the **Players online** chart with CPU and RAM. This shows you at how many players your server reaches its limits.

> [!NOTE]
> Depending on the usage, the page may also show a recommendation below a chart, e.g. for more memory or a different class. The **Computing power (CPU)** chart can also show which class your server runs in, e.g. "Your server runs in the Standard class.", together with the link **Compare classes**.

## Adjust resources

If you got an email about a resource warning, see [Respond to a resource warning](/tutorials/general/understand-monitoring-warnings) to learn what it means.

If the metrics show that your server lacks resources, you can adjust them directly in the dashboard:

- **More memory or storage:** Click the **Change Resources** icon in your server's header or select **Change Resources** under **Actions**. You can also find the **Change resources** link in the **Resource usage** box on the **Overview** page. Learn more in [Change Resources](/tutorials/gameserver/change-resources).
- **More computing power:** If the computing power is not enough, select **Switch class** under **Actions**. Learn more in [Change Performance Class](/tutorials/gameserver/change-performance-class).

> [!TIP]
> Check the metrics again over a few days after a change. This shows you whether the new resources fit your player count.
