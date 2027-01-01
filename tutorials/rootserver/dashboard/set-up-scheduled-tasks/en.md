---
slug: "set-up-scheduled-tasks"
language: "en"
title: "How to Set Up Scheduled Tasks for Your Root Server"
description: "Schedule and manage automatic backups, starts, stops and restarts for your root server"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-27"
cta: "rootserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Scheduled Tasks"
sort: 10
related: ["rootserver/dashboard/create-and-restore-backups", "rootserver/dashboard/overview-and-power", "rootserver/tips-troubleshooting/create-cronjobs", "rootserver/dashboard/change-resources-and-addons"]
---

Under **Schedules** in your root server's dashboard you let your server do things automatically, e.g. create a backup every night or start and stop at fixed times. You decide what should happen, how often and at what time, and you can pause, change or run each task right away at any time.

> [!NOTE]
> Scheduled tasks in the dashboard control the server from outside, e.g. starting, stopping and backups. To run commands or scripts on a schedule inside your operating system, use cron jobs, see [Create cron jobs](/tutorials/rootserver/tips-troubleshooting/create-cronjobs).

## Prerequisites

- You need the team permission **Scheduled Tasks** for the page.
- You also need the matching permission for each action: **Start & Stop** for start, stop, restart and force stop, **Backups** for backups. Actions you lack the permission for are not offered in the dialog.
- While your server is expired, the page is not available. While it is suspended, you cannot create tasks.

How many tasks you can create depends on your package. Next to the **Schedules** heading you see how many slots are still free. Once all are used and your package offers more slots, team owners see the button **Book more slots** instead of **Create schedule**.

## Available actions

| Action | What happens |
| --- | --- |
| **Start** | Starts the server when it is off. |
| **Stop** | Shuts the server down cleanly. Optionally with **Force stop after timeout**. |
| **Restart** | Stops the server hard and starts it again. |
| **Backup** | Creates a backup of the server. |
| **Force stop** | Turns the server off immediately, without a clean shutdown. Unsaved data is lost. |

> [!WARNING]
> The hint in the dialog describes **Restart** as a clean shutdown followed by a start. On a root server, however, the restart is hard: the server is stopped without the operating system shutting down cleanly. Unsaved data can be lost. If you need a clean restart, schedule a **Stop** task and a later **Start** task.

### Stop with a time limit

**Stop** sends your operating system the signal to shut down. If the system does not react or takes too long, the server stays on. If you enable **Force stop after timeout**, the server is stopped hard automatically after 120 seconds if it is not off by then.

## Create a scheduled task

1. **Open schedules**\
   Open your root server's dashboard and click **Schedules** in the left sidebar.

2. **Create a schedule**\
   Click **Create schedule**. The **Create schedule** dialog opens with the **Action** step.

   !["Schedules" page with the note "20 of 20 schedules left" and the "Create schedule" button highlighted](images/01-zeitplan-erstellen.en.webp)

3. **Choose the action**\
   Under **Action**, choose what should happen automatically. The **Name** is suggested from the action and the schedule, but you can change it. Depending on the action, further options appear, e.g. **Force stop after timeout** for **Stop**.

4. **Set the condition**\
   If **Only while the server is running** is enabled, this run is skipped while your server is off. Leave this option off for the **Start** action. Then click **Next**.

   !["Create schedule" dialog in the "Action" step with the "Action" choice (Start, Stop, Restart, Backup, Force stop) (1) and the enabled "Only while the server is running" switch (2)](images/02-zeitplan-aktion.en.webp)

5. **Set the schedule**\
   At the top of the **Schedule** step, choose when the task runs: at a **Time**, every few **Minutes** or **Hours**, or **Monthly**. For **Time**, set the time exact to the minute under **At** and the days under **On these days** (**Daily**, **Weekdays**, **Weekend** or individual weekdays). For **Minutes** and **Hours**, **Only within a time window** limits the task to a period in full hours. Then click **Next**.

   !["Create schedule" dialog in the "Schedule" step with the choice Time, Minutes, Hours or Monthly, "Time" picked (1), the time 04:00 under "At" (2) and the weekdays under "On these days" (3)](images/03-zeitplan-wiederholung.en.webp)

6. **Save the schedule**\
   In the **Overview** step, check the action, the schedule and the next runs and click **Save schedule**. The task is active immediately.

   !["Create schedule" dialog in the "Overview" step with action and schedule, with "The next runs" highlighted (1), below it the "Save schedule" button](images/04-zeitplan-uebersicht.en.webp)

All times are in your time zone. The dialog tells you which one it is.

> [!NOTE]
> **Minimum intervals**\
> Backups run at most once an hour, restarts at most every 30 minutes, start, stop and force stop at most every 15 minutes. Shorter intervals cannot be selected in the dialog.

## Automatic backups

A few things apply to backups in particular:

- **Backup slots:** When creating the task, you see how many of your backup slots are already in use.
- **Auto-cleanup old backups:** If this option is enabled and all slots are used, the oldest unlocked backup is deleted once the new one is finished. Locked backups are never deleted. For a new task, the option is preselected.
- **Without auto-cleanup:** If all slots are used, no new backup is created and the run fails.
- **Name in the list:** On the **Backups** page, automatic backups are named "Schedule:" followed by the name of the task.

!["Create schedule" dialog with the "Backup" action, below it the "Backup slots 3 of 5 used" display (1) and the enabled "Auto-cleanup old backups" switch (2)](images/05-backup-aufgabe.en.webp)

The 15-minute waiting time between two manual backups does not apply to scheduled backups. To learn how to lock and restore backups, see [Create, restore and lock backups](/tutorials/rootserver/dashboard/create-and-restore-backups).

> [!TIP]
> If **Presets** are shown at the bottom of the page, you can use them to create common tasks with a few clicks.

## Example: nightly backup with a clean restart

1. **Schedule the backup**\
   Create a task with the **Backup** action. In the **Schedule** step choose **Time**, under **On these days** choose **Daily** and under **At** 03:00. Leave **Auto-cleanup old backups** enabled.

2. **Schedule the shutdown**\
   Create a task with the **Stop** action that runs daily at 04:00 in the same way, and enable **Force stop after timeout**.

3. **Schedule the start**\
   Create a task with the **Start** action that runs daily at 04:15. Leave **Only while the server is running** off here.

Leave enough time between backup and stop so the backup can finish. If another schedule is still running for this server at the scheduled time, the run is skipped. With **View History** you then see the state **Skipped**.

## Manage tasks

On the **Schedules** page you see all tasks with **Frequency**, **Next Execution**, **Status** and **Last Run**. The menu of each row offers these actions:

| Action | Description |
| --- | --- |
| **Execute Now** | Runs the task once right away, regardless of the schedule. |
| **View History** | Shows the previous runs with their result. |
| **Edit** | Opens the **Edit schedule** dialog. Changes apply from the next run. |
| **Duplicate** | Opens the **Create schedule** dialog with all values of the task as a copy. It is only created when you save. |
| **Deactivate** / **Activate** | Pauses or resumes the task. |
| **Delete** | Removes the task after you confirm in the **Delete Schedule** dialog. |

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard and include the server ID and the name of the task.
