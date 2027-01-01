---
slug: "set-up-scheduled-tasks"
language: "en"
title: "How to Set Up Scheduled Tasks on Your Game Server"
description: "Schedule automatic backups, restarts and console commands on a game server"
tags: []
date: "2026-10-20"
visibility: "public"
updated: "2026-12-30"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Set Up Scheduled Tasks"
sort: 10
related: ["gameserver/create-backup", "gameserver/server-overview-and-power", "gameserver/use-console", "general/teams/manage-roles-and-permissions"]
---

Since EmeraldHost 2.0, you can create scheduled tasks under **Schedules** in your server's dashboard. This lets your server do things automatically, e.g. regular restarts, backups or console commands. You decide how often and at what time a task runs, and you can pause, change or start it manually at any time.

> [!NOTE]
> You can create up to 20 schedules per server. How many you can still create is shown at the top of the **Schedules** page.

## Available actions

| Action | Description | At most every |
| ------ | ----------- | ------------- |
| **Start** | Starts your server when it is off. | 15 minutes |
| **Stop** | Shuts your server down cleanly. | 15 minutes |
| **Restart** | Shuts your server down cleanly and starts it again. | 30 minutes |
| **Backup** | Creates a backup of your server. | 60 minutes |
| **Send command** | Sends a command to the console, e.g. a message to all players. | 5 minutes |
| **Wipe** | Creates a backup and then resets the world. Only for games that support wipes, e.g. [Rust](/tutorials/gameserver/rust/wipe-server). | 1 day |

The **At most every** column shows the shortest gap between two runs of the same task. The wizard does not offer shorter intervals and shows e.g. "Restarts run at most every 30 minutes." If you change the action, it adjusts the schedule automatically and tells you so.

## Required permissions

If you are not the owner of the team, your role needs the **Scheduled Tasks** permission. On top of that, each action needs the permission it also requires when you do it by hand:

| Action | Additional permission |
| ------ | --------------------- |
| **Start**, **Stop**, **Restart** | **Start & Stop** |
| **Send command** | **Console: Send Commands** |
| **Backup** | **Backups** |
| **Wipe** | **Worlds** |

This applies to creating, editing, pausing, deleting and manually running a task. If you lack the permission for an action, you cannot manage tasks with that action. If you lack all of them, the wizard shows the hint "You are missing the rights for every action. The team owner can grant them to you." To learn how roles work, see [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).

## Create a scheduled task

1. **Open Schedules**\
   Open your server's dashboard and click **Schedules** in the left sidebar.

2. **Create a schedule**\
   Click **Create schedule**.

3. **Choose the action**\
   In the **Action** step, choose what should happen automatically. The **Name** is suggested from the action and the schedule, but you can change it.

   For **Send command**, enter the command in the **Command** field just as you would in the console, without a `/` at the start.

   !["Create schedule" wizard at the "Action" step with the action "Restart" selected (1) and the option "Only while the server is running" enabled (2)](images/01-zeitplan-aktion-waehlen.en.webp)

4. **Only while the server is running**\
   If **Only while the server is running** is enabled, this run is skipped while your server is off. This option is not shown for the **Start** action. Then click **Next**.

5. **Set the schedule**\
   In the **Schedule** step, define when and how often the task should run. At the top, choose the kind of schedule:

   | Choice | When the task runs |
   | ------ | ------------------ |
   | **Time** | Once on every selected day, exact to the minute at the time under **At**, e.g. 01:58 |
   | **Minutes** | Every few minutes, e.g. every 30 minutes |
   | **Hours** | Every few hours, e.g. every 6 hours |
   | **Monthly** | On a certain day of the month at the time under **At** |

   Except for **Monthly**, you choose the weekdays under **On these days** (**Daily**, **Weekdays**, **Weekend** or individual days). Then click **Next**.

   > [!NOTE]
   > All times are in your time zone, e.g. Europe/Berlin.

   For **Minutes** and **Hours**, **Only within a time window** limits the task to a specific period. The time window applies to full hours. If a task should run at an exact time, use **Time**.

   !["Create schedule" wizard at the "Schedule" step with the choice of Time, Minutes, Hours and Monthly, "Time" picked (1), the time 04:00 under "At" (2) and the weekdays under "On these days" (3)](images/02-zeitplan-festlegen.en.webp)

6. **Save the schedule**\
   In the **Overview**, check the action, the schedule and the next runs, and click **Save schedule**. The task is active immediately after saving.

> [!TIP]
> Under **Presets** you find ready-made schedules, e.g. **Daily Restart at 4 AM**, **Daily Backup at 3 AM** or **Backup every 6 hours**. This lets you create common tasks with just a few clicks.

!["Presets" section of the "Schedules" page with the filters All, Backup, Restart and Commands and the ready-made tasks; the preset "Daily Restart at 4 AM" is highlighted](images/03-vorlagen.en.webp)

## Automatic backups

A few things apply to backups in particular:

- **At most once per hour:** Backups run at most once per hour.
- **Backup slots:** When creating the task, you see how many of your backup slots are already in use.
- **Auto-cleanup old backups:** If this option is enabled and all slots are in use, the oldest unlocked backup is deleted. Locked backups are never deleted.

!["Create schedule" wizard at the "Action" step with the action "Backup" selected; the "Backup slots" display with 4 of 5 used and the enabled switch "Auto-cleanup old backups" are highlighted (1)](images/04-backup-alte-loeschen.en.webp)

> [!WARNING]
> If **Auto-cleanup old backups** is off and all backup slots are in use, no new backup is created and the run fails. The same happens when all existing backups are locked.

> [!TIP]
> Lock important backups so they are not deleted automatically. To learn how, see [Create Backup](/tutorials/gameserver/create-backup).

On a trial server you cannot schedule backups. The other actions are available there.

## Example: daily restart with announcements

This way your server restarts every night at 02:00 and your players are warned in the game beforehand. You create a separate task for each announcement and for the restart:

1. **Create the first announcement**\
   Create a task with the **Send command** action. Under **Command**, enter the message to all players. The command you need depends on the game, e.g. `say The server restarts in 15 minutes` in Minecraft. In the **Schedule** step, set 01:45 under **Time** and save the schedule.

2. **Duplicate further announcements**\
   In the row of the announcement, click the menu (**…**) and then **Duplicate**. Adjust the text and the time, e.g. to 01:55 and 01:58, and save.

   !["Create schedule" wizard at the "Schedule" step for the announcement: the time 01:58 is set under "At" and highlighted (1)](images/06-ansage-uhrzeit.en.webp)

3. **Create the restart**\
   Create a task with the **Restart** action that runs daily at 02:00.

Each announcement uses one slot for scheduled tasks.

## Manage tasks

On the **Schedules** page you see all schedules you have created with **Frequency**, **Next Execution** and **Last Run**. Each row has a menu (**…**) on the right with these entries:

| Entry | What happens |
| ----- | ------------ |
| **Execute Now** | Runs the task once right away, regardless of its schedule. |
| **View History** | Opens the **Execution History** with the previous runs and their output. The last 50 runs are kept per task. |
| **Edit** | Opens the wizard again to change the action or the schedule. Changes apply from the next run. |
| **Duplicate** | Opens the wizard with all values of the task as a copy. Change e.g. the time and save, only then is the new task created. |
| **Deactivate** / **Activate** | Pauses the task or turns it back on. A paused task shows **Paused** under **Next Execution**. |
| **Delete** | Removes the task for good. This cannot be undone. |

![Table of the scheduled tasks with the open menu (…) of the task "Daily Restart at 4 AM": "Execute Now", "View History", "Edit", "Duplicate" (highlighted, 1), "Deactivate" and "Delete"](images/05-aufgaben-menue.en.webp)

In the history, a run can show up as **Skipped**, e.g. when **Only while the server is running** was enabled and your server was off, or with the hint "Another schedule is already running for this server".

> [!NOTE]
> Once your server's runtime has expired, the dashboard only takes you to the **Overview**. You can reach the **Schedules** page again once you have renewed the server. See [Renew your server](/tutorials/gameserver/renew-server).
