---
slug: "wipe-server"
language: "en"
title: "How to Wipe Your Rust Server and Set the Wipe Countdown"
description: "Wipe a Rust server by hand or automatically, keep or delete blueprints, generate a new map and set the in-game wipe countdown correctly"
tags: []
date: "2026-12-31"
visibility: "public"
cta: "gameserver"
product_keys: ["rust"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Wipe Server"
sort: 15
related: ["gameserver/rust/change-seed", "gameserver/rust/change-world-size", "gameserver/rust/create-backup", "gameserver/manage-worlds"]
---

With a wipe, your Rust server starts over: the map, buildings and saves are deleted, and the server creates everything again on the next start. You start it by hand on the **Worlds** page or schedule it under **Schedules**, so your server wipes itself automatically.

> [!IMPORTANT]
> The wipe countdown in the game deletes nothing. It only shows a date and controls the events before the wipe. You always start or schedule the wipe itself in the dashboard.

## What gets deleted

For the wipe, you choose between two levels:

| Level | Gone | Stays |
| ----- | ---- | ----- |
| **Map wipe** | map, buildings, boxes and player positions | learned blueprints, settings, plugins |
| **Map and blueprint wipe** | the same as with the map wipe, plus all learned blueprints | settings, plugins |

> [!NOTE]
> Plugin data in the `oxide/data` folder or, with Carbon, `carbon/data`, e.g. kits or teleport points, stays with both levels. To reset it as well, delete the matching files in the **File Manager** while the server is stopped.

## Wipe the server

1. **Open the worlds page**\
   Open the dashboard of your server and click **Worlds** in the left sidebar.

2. **Select reset**\
   Click **Reset** on the card of your world. The **Reset world** dialog opens.

   !["Worlds" page of a Rust server with the "World" card (location "rust"): the "Reset" button next to "Download" is highlighted](images/01-welt-zuruecksetzen.en.webp)

3. **Choose the scope**\
   Under **Scope**, choose either **Map wipe** or **Map and blueprint wipe**.

4. **Create a backup**\
   Leave **Create a backup first** turned on. You need a free backup slot and the **Backups** permission in the team for it. Without a backup, the old state cannot be brought back.

5. **Confirm**\
   Click **Stop, reset and start**. Your server stops, is wiped and starts again. Generating a new map can take a few minutes.

   !["Reset world" dialog: "Map wipe" is selected under "Scope" (1), "Create a backup first" is turned on (2), below it the button "Stop, reset and start" (3)](images/02-umfang-waehlen.en.webp)

> [!WARNING]
> A normal restart does not wipe your server. But if you have changed the **Seed**, **World size** or **Map**, Rust loads a different map on the next start, without the previous buildings. So only change these values together with a wipe.

## Generate a different map

The same **Seed** and the same **World size** give the same map. To play on a new map after the wipe, enter a new seed first:

1. **Stop the server**\
   Stop your server in the dashboard.

2. **Change the seed**\
   Open the **Config Editor** and enter a new number in the **Seed** field in the **World and map** section. Save the setting.

   ![Config Editor, search "Seed" in the "World and map" section: the "Seed" field holds the number 1337420 and is highlighted](images/03-seed-aendern.en.webp)

3. **Wipe the server**\
   Run the wipe as described above. Because your server is stopped, the button is called **Reset** here.

4. **Start the server**\
   Start your server. Rust generates the new map while starting.

To set the next maps in advance, use **My maps** in the [scheduled wipe](#schedule-the-wipe).

Learn more in [Change the seed](/tutorials/gameserver/rust/change-seed) and [Change the world size](/tutorials/gameserver/rust/change-world-size).

## Wipe for the monthly update

The big Rust update is released on the first Thursday of the month, usually around 19:00 London time. As a rule, Rust also resets the map with it. On that day, proceed as follows:

1. **Inform your players**\
   Tell your players in advance when you are going to wipe.

2. **Wait for the update**\
   Wait until the update has been released. It can be an hour or two late.

3. **Wipe the server**\
   Run the wipe. If **Automatic updates** is turned on in the **Config Editor**, your server also downloads the new version on that start.

If you do not want to be there yourself on that day, schedule the wipe as described in the next section.

## Schedule the wipe

1. **Open Schedules**\
   Open the dashboard of your server, click **Schedules** in the left sidebar and then **Create schedule**.

2. **Choose the wipe**\
   Under **Action**, choose **Wipe**, and under **What gets deleted?** either **Map wipe** or **Map and blueprint wipe**.

   !["Create schedule" wizard at the "Action" step: "Wipe" is selected (1), "Map wipe" under "What gets deleted?" (2)](images/04-wipe-planen.en.webp)

3. **Choose the map**\
   Under **Map after the wipe**, choose which map comes next:

   | Choice | Map after the wipe |
   | ------ | ------------------ |
   | **Same map** | stays as set in the **Config Editor** |
   | **Random map** | a new seed every time, the size stays the same |
   | **My maps** | the next map from your own list |

   With **My maps**, you enter **Seed** and **Size** for each map, up to 20 maps are possible. The map for the next wipe is at the top, and you change the order with the arrows. After the last map, the list starts again from the beginning.

   !["Create schedule" wizard at the "Action" step: "My maps" is selected under "Map after the wipe" (1), below it are two maps with seed and size (2)](images/05-karte-waehlen.en.webp)

4. **Mind the backup slots**\
   A backup is created before every wipe and takes up a backup slot. Once all slots are used, nothing is deleted and the wipe does not take place. With **Auto-cleanup old backups**, the oldest unlocked backup makes room as soon as the new one is finished. Then click **Next**.

   !["Create schedule" wizard at the "Action" step, at the very bottom: 2 of 5 backup slots are used, the switch "Auto-cleanup old backups" is highlighted](images/06-backup-plaetze.en.webp)

5. **Set the date**\
   Choose the time, the weekday and the **Rhythm** and click **Next**. The table below shows what the three rhythms mean.

   !["Create schedule" wizard at the "Schedule" step: 21:00 (1), Thursday (2) and the rhythm "First week of the month" (3) are set](images/07-rhythmus.en.webp)

6. **Check and save**\
   At the bottom of the **Overview**, check **The next runs**. With **My maps**, it also shows which map comes when. Then click **Save schedule**.

   !["Create schedule" wizard at the summary: the next dates of the wipe are highlighted at the bottom, each the first Thursday of the month at 09:00 PM with the map that comes afterwards](images/08-naechste-termine.en.webp)

| Rhythm | On Thursdays the wipe runs | Matching server tag |
| ------ | -------------------------- | ------------------- |
| **Every week** | every Thursday | `weekly` |
| **Every two weeks** | on the first, third and fifth Thursday of the month | `biweekly` |
| **First week of the month** | on the first Thursday of the month | `monthly` |

For the monthly update, Thursday, 21:00 German time and **First week of the month** work well. If the update is late, the wipe still runs at the scheduled time, so choose a slightly later time to be safe.

> [!NOTE]
> If the backup fails, your game data stays untouched and you get a notification. So keep some distance to other scheduled backups. If your server was off, it stays off after the wipe.

In a team, you need the **Scheduled Tasks** and **Worlds** permissions for this. Learn more about schedules in [Set up scheduled tasks](/tutorials/gameserver/set-up-scheduled-tasks).

## Set the wipe countdown

Rust shows a countdown to the next wipe in the missile silo. About 24 hours before the date, it also triggers events, e.g. the flyover of an F-15. Rust calculates the date from the wipe tag of your server:

| Tag | Next date |
| --- | --------- |
| `weekly` | every Thursday |
| `biweekly` | on the first and third Thursday of the month, with an extra Thursday when three weeks lie in between |
| `monthly` | on the first Thursday of the month |

Without further settings, the time is 19:00 London time.

1. **Open the Config Editor**\
   Open the **Config Editor** in the dashboard.

2. **Enter the tag**\
   In the **General** section, enter the tag that matches your wipe rhythm in the **Server tags** field. Use only one of the three tags. You can set up to four tags in total, e.g. `monthly`, `vanilla` and `EU`.

   ![Config Editor, search "Server tags" in the "General" section: the "Server tags" field holds "monthly", "vanilla" and "EU" and is highlighted](images/09-server-tags.en.webp)

3. **Save and restart**\
   Save the setting and restart your server.

4. **Check the date**\
   Enter `PrintWipe` in the **Console**. Rust then shows you how the countdown is set.

> [!TIP]
> If you see events before a wipe although you are not planning one, the tag usually does not match your rhythm. Your save is not in danger. To turn the events off completely, add `eventschedulewipeoffset.event_hours_before_wipe 0` to `server.cfg`.

### Set your own date

If you wipe on a different day, set the date with a UNIX timestamp. To do so, open **Expert mode** in the **Config Editor**, select `server.cfg` under **Files** on the left and add a line. If the file does not exist yet, save the **Server tags** first, which creates it.

```text title="server.cfg"
wipetimer.wipeUnixTimestampOverride 1799348400
```

The timestamp in the example stands for January 7, 2027 at 19:00 London time. It takes precedence over the tag. Once it is in the past, Rust ignores it and follows the tag again.

If the countdown should regularly end on a different weekday or at a different time, use these lines together with the tag:

```text title="server.cfg"
wipetimer.wipeDayofWeek 5
wipetimer.wipeHourofDay 18
wipetimer.wipeTimezone "Europe/Berlin"
```

The example sets the countdown to Friday at 18:00 German time. `4` stands for Thursday, `5` for Friday.

Save the file afterwards and restart your server.

The [Rust Wiki](https://wiki.facepunch.com/rust/server-wipe-timer) explains all countdown settings. If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
