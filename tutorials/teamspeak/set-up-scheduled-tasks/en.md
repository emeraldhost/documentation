---
slug: "set-up-scheduled-tasks"
language: "en"
title: "How to Set Up Scheduled Tasks for Your TeamSpeak Server"
description: "Schedule start, stop, restart and backups of your TeamSpeak server and manage existing schedules"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-27"
cta: "teamspeak"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Set Up Scheduled Tasks"
sort: 6
related: ["teamspeak/create-and-restore-backups", "teamspeak/overview-and-settings", "gameserver/set-up-scheduled-tasks", "general/teams/manage-roles-and-permissions"]
---

Under **Scheduled Tasks**, you let your TeamSpeak server do things automatically, e.g. restart every night or create a backup on a regular basis. You decide how often and at what time a task runs, and you can pause, change or start it by hand at any time.

## Prerequisites

- In your team, you have the **Scheduled Tasks** permission. Without it, the entry in the sidebar is greyed out.
- Each action also needs the permission it requires when you do it by hand, see [Required permissions](#required-permissions).

## Available actions

| Action | Description | At most every |
| ------ | ----------- | ------------- |
| **Start** | Starts the server when it is off. | 15 minutes |
| **Stop** | Shuts the server down cleanly. | 15 minutes |
| **Restart** | Shuts the server down cleanly and starts it again. | 30 minutes |
| **Backup** | Creates a backup of the server. | 60 minutes |

The **At most every** column shows the shortest gap between two runs of the same task. The wizard does not offer shorter intervals and tells you so, e.g. with "Restarts run at most every 30 minutes." Console commands as on a game server are not available for TeamSpeak.

<a name="required-permissions"></a>

## Required permissions

If you are not the owner of the team, you need one more permission for each action on top of **Scheduled Tasks**:

| Action | Additional permission |
| ------ | --------------------- |
| **Start**, **Stop**, **Restart** | **Start & Stop** |
| **Backup** | **Backups** |

This applies to creating, editing, pausing, deleting and manually running a task. The wizard does not offer actions you lack the permission for. If you lack all of them, it shows the hint "You are missing the rights for every action. The team owner can grant them to you." To learn how roles work, see [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).

## Create a scheduled task

1. **Open the dashboard**\
   Open the dashboard of your TeamSpeak server.

2. **Open the scheduled tasks**\
   In the left sidebar, click **Scheduled Tasks**. The **Schedules** page opens. Next to the page title, you see how many tasks you can still create, e.g. "18 of 20 schedules left".

3. **Create a schedule**\
   Click **Create schedule**. The **Create schedule** wizard opens with the steps **Action**, **Schedule** and **Overview**.

   ![List of scheduled tasks with two schedules, the search field and the "Create schedule" button highlighted (1)](images/03-zeitplan-erstellen.en.webp)

4. **Choose the action**\
   Under **Action**, choose what should happen automatically. The **Name** is suggested from the action and the schedule, but you can change it.

   !["Create schedule" wizard at the "Action" step with the choice under "Action" (1) and the option "Only while the server is running" (2) highlighted](images/04-aktion-waehlen.en.webp)

5. **Only while the server is running**\
   If **Only while the server is running** is enabled, the run is skipped while your server is off. This option is not shown for the **Start** action. Then click **Next**.

6. **Set the schedule**\
   At the top, choose **Time**, **Minutes**, **Hours** or **Monthly**. With **Time**, the task runs exact to the minute at the time you set under **At**. With **Minutes** and **Hours**, you set every how many minutes or hours it runs. Except for **Monthly**, you also choose on which days it runs (**Daily**, **Weekdays**, **Weekend** or individual weekdays). For **Minutes** and **Hours**, **Only within a time window** limits the task to a period in full hours with **From** and **To**. Then click **Next**.

   > [!NOTE]
   > All times are in your time zone. The wizard shows you which one that is.

   !["Create schedule" wizard at the "Schedule" step with the choice between time, minutes, hours and monthly (1) and the "Next" button (2) highlighted](images/06-zeitplan-festlegen.en.webp)

7. **Save the schedule**\
   In the **Overview**, check the action, the schedule and **The next runs**. **Change** takes you back to the matching step. Click **Save schedule**. The task is active right after saving.

   !["Create schedule" wizard at the "Overview" step with action, schedule and the next runs and the "Save schedule" button highlighted (1)](images/07-zeitplan-speichern.en.webp)

If there are **Presets** for your server, you find them below the list. Clicking a preset opens the wizard directly on the **Overview**, with every value already filled in.

!["Presets" section below the list of scheduled tasks with the filters All, Backup and Restart and four presets, e.g. "Daily Backup at 3 AM"](images/08-vorlagen.en.webp)

## Automatic backups

When you choose the **Backup** action, **Backup slots** shows how many slots are already in use. The **Auto-cleanup old backups** option is already switched on for a new backup schedule: once all slots are in use, the oldest backup is deleted.

!["Create schedule" wizard with the action "Backup", the "Backup slots" display (1) and the enabled option "Auto-cleanup old backups" (2) highlighted](images/09-automatische-backups.en.webp)

> [!WARNING]
> Backups of your TeamSpeak server cannot be locked. With **Auto-cleanup old backups**, the oldest backup is always replaced. If you switch the option off and all slots are in use, no new backup is created and the run fails.

Automatic backups appear under **Backups** with the name `Schedule: <schedule name>`. To learn how to restore backups and book more slots, see [Create and restore backups](/tutorials/teamspeak/create-and-restore-backups).

## Example: nightly restart with a backup

1. **Create the backup**\
   Create a task with the **Backup** action that runs daily at 03:00.

2. **Create the restart**\
   Create a second task with the **Restart** action that runs daily at 04:00.

This way you save the current state every night before your server restarts.

## Manage tasks

On the **Schedules** page you see all schedules with **Frequency**, **Next Execution**, status and **Last Run**. With the **Search schedules...** field you find a schedule by its name. Each row has a menu (**…**) on the right with these entries:

| Entry | What happens |
| ----- | ------------ |
| **Execute Now** | Runs the task once right away, regardless of its schedule. You get the message "Schedule execution started". |
| **View History** | Opens the **Execution History** with the previous runs and their output. |
| **Edit** | Opens the **Edit schedule** wizard on the **Overview**. Changes apply from the next run, previous runs stay in the history. |
| **Duplicate** | Opens the **Create schedule** wizard with all values of the task as a copy. It is only created when you save. |
| **Deactivate** / **Activate** | Pauses the task or turns it back on. A paused task shows **Paused** under **Next Execution**. |
| **Delete** | Opens the **Delete Schedule** dialog. **Delete Schedule** removes the task for good, this cannot be undone. |

![List of scheduled tasks with the columns Frequency, Next Execution, Status and Last Run, the menu of the backup schedule (daily at 03:00) open and the "Execute Now" entry highlighted (1)](images/10-aufgaben-verwalten.en.webp)

You can always open **View History**. You only see the other entries if you have the permission for the task's action. In the history, a run can show up as **Skipped**, e.g. when **Only while the server is running** was enabled and your server was off, or when another schedule was already running for this server at the same time.

## When all slots are in use

When all task slots are in use, the page shows e.g. "all 20 schedule slots used" next to the title, and the presets are locked. Then delete a task you no longer need. If your package offers more slots and you are allowed to change resources, you see the **Book more slots** button instead of **Create schedule**. More slots cost extra; you see what you pay in the **Change resources** dialog before you confirm.

> [!TIP]
> Once your server's runtime has expired, the **Schedules** page takes you back to the **Overview** until you have renewed the server. If your server is suspended, you still see your tasks and their history, but you cannot create, change or run them. Learn more in [Manage your TeamSpeak server in the dashboard](/tutorials/teamspeak/overview-and-settings). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
