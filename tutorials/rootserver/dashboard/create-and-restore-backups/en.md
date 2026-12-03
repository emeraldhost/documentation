---
slug: "create-and-restore-backups"
language: "en"
title: "How to Create, Lock and Restore Backups of Your Root Server"
description: "Create backups of your root server, protect them from deletion, restore them and add backup slots"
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
short_title: "Create Backups"
sort: 7
related: ["rootserver/dashboard/set-up-scheduled-tasks", "rootserver/dashboard/reinstall-operating-system", "rootserver/dashboard/change-resources-and-addons", "rootserver/dashboard/overview-and-power"]
---

A **backup** saves your complete root server: operating system, programs, settings and data. If something goes wrong after an update or you deleted something by accident, you reset the server to the saved state. This guide shows you how to create, lock, restore and delete backups.

> [!NOTE]
> You need the team permission **Backups**. It also lets a member restore and delete backups. While your server is expired, the page is not available. While it is suspended, you cannot create backups.

## Create a backup

1. **Open the dashboard**\
   Open your root server's dashboard.

2. **Open backups**\
   In the left sidebar, click **Backups**.

3. **Open the dialog**\
   Click **Create Backup**. The **Create Backup** dialog opens.

   ![Backup list of a rootserver with three backups, one of them locked, and the "Create Backup" button highlighted](images/01-backup-erstellen.en.webp)

4. **Name the backup**\
   Under **Backup Name**, enter a name you will recognize later, e.g. "Before Update". Without a name, the backup cannot be started.

   !["Create Backup" dialog with the backup name "Vor Update" in the highlighted "Backup Name" field](images/02-backup-benennen.en.webp)

5. **Start the backup**\
   Click **Create**. You get the message "Backup is being created". The backup appears in the list with the state **In Progress** and changes to **Done** once it has finished. Only then do you also see its size.

Your server keeps running during the backup. The dialog talks about a "snapshot": this means the same backup of the whole server, there is no separate snapshot feature.

> [!TIP]
> Always create a fresh backup before bigger changes such as a system update, a reinstallation or restoring an older backup.

### Waiting time between two backups

Between two manually created backups you have to wait 15 minutes. If you try earlier, "Backup cooldown active" appears with the remaining waiting time. Backups from scheduled tasks are not affected by this.

While a backup is running, other server actions such as starting, stopping, a reinstallation or firewall changes are blocked and "Server unavailable" appears. Wait until the backup is **Done**.

## Backup slots

Next to the **Backups** heading you see how many backups you can still create. This display shows how many slots your package includes.

When all slots are used, the **Create Backup** dialog shows the notice "You have … of … backups. To create a new backup, an old one must be deleted." You then have two options:

- **Automatically delete oldest backup**\
  If you check this option, the oldest unlocked backup is deleted. This only happens after the new backup has finished successfully. If all backups are locked, "All backups are locked" appears and no new backup is created.
- **Add backup slots**\
  With this button at the top right of the page you book more slots. The **Change resources** dialog opens, as described in [Change resources and book addons](/tutorials/rootserver/dashboard/change-resources-and-addons). Only team owners see the button, and only while your package still offers more slots.

!["Create Backup" dialog with 5 of 5 backup slots in use, the note that an old backup has to be deleted and the "Automatically delete oldest backup" option highlighted](images/03-backup-plaetze-voll.en.webp)

## Manage backups

Each row in the list has a menu on the right with the following actions:

| Action | Description |
| --- | --- |
| **Restore** | Resets your server to the state of the backup. Only for backups with the state **Done**. |
| **Lock** | Protects the backup from automatic and accidental deletion. |
| **Unlock** | Removes the lock again. |
| **Delete** | Removes the backup permanently. Not available for locked backups. |

The **Search backups...** field finds a backup by its name.

## Restore a backup

1. **Open the menu**\
   In the row of the backup, open the menu and choose **Restore**. The **Restore Backup** dialog opens with the name of the backup.

   ![Backup list with the menu of the backup "Nach Einrichtung Webserver" open and the "Restore" entry highlighted](images/04-backup-wiederherstellen.en.webp)

2. **Read the warning**\
   The dialog warns: "The current server state will be completely overwritten and cannot be recovered. The server will be stopped during the restore."

3. **Start the restore**\
   Click **Restore**, or **Cancel** to change nothing. You get the message "Backup is being restored".

During the restore, your server is stopped without a clean shutdown. Afterwards it is started again with the state of the backup. Meanwhile the header shows the notice **Action in Progress**.

> [!WARNING]
> Everything you changed or saved on the server after the time of the backup is lost. If you want to keep the current state, create a new backup first.

## Delete a backup

1. **Open the menu**\
   In the row of the backup, open the menu and choose **Delete**. If **Delete** is greyed out, the backup is locked: choose **Unlock** first.

2. **Confirm the deletion**\
   In the **Delete Backup** dialog, click **Delete**. The backup disappears from the list once it has been removed for good. This can take a few minutes.

> [!IMPORTANT]
> This action cannot be undone. Lock important backups with **Lock** so they are neither deleted by accident nor automatically.

## Automatic backups

Under **Schedules** you can let your server create a backup automatically on a regular basis, e.g. every night. In the list, these backups are named "Schedule:" followed by the name of the task. To learn how, see [Scheduled tasks for your root server](/tutorials/rootserver/dashboard/set-up-scheduled-tasks).

If the automatic cleanup deleted a backup to make room, a line below the list tells you which backup it was.

## What a backup does not include

> [!NOTE]
> If you booked external storage as an additional disk, it is not included in the backup by default. Back up the data on it in another way as well.

If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard and include the server ID and the name of the backup.
