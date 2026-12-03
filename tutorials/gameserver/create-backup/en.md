---
slug: "create-backup"
language: "en"
title: "How to Create a Backup of Your Game Server"
description: "Create, download, lock and restore a backup on a game server"
tags: []
date: "2026-04-14"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Create Backup"
sort: 9
related: ["gameserver/set-up-scheduled-tasks", "gameserver/change-resources", "gameserver/use-instances", "gameserver/reinstall-or-update-server"]
---

With a backup, you save your entire server with one click: world, configurations and all other data. You can restore earlier states at any time, download backups and lock important backups to protect them from accidental deletion.

> [!NOTE]
> To use backups, you need the **Backups** permission in your team. It lets you create, restore and delete backups. Backups are not available on a trial server: "This page is not available on a trial server."

## Create a backup

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open backups**\
   In the left sidebar, click on **Backups**.

3. **Create new backup**\
   Click **Create Backup**. The **Create Backup** dialog opens.

   ![Backup list of a gameserver with two backups, one of them locked, and the "Create Backup" button highlighted](images/01-backup-erstellen.en.webp)

4. **Name the backup**\
   Enter a name in the **Backup Name** field that helps you recognize the backup later, e.g. "Before mod update". You cannot create the backup without a name.

   !["Create Backup" dialog with the name "Vor Mod-Update" in the "Backup Name" field (1) and the "Create" button highlighted (2)](images/02-backup-benennen.en.webp)

5. **Start the backup**\
   Click **Create**. You see the message "Backup is being created" with the note that this may take several minutes. Meanwhile, the backup shows its progress in the table.

6. **Check the backup**\
   Once the backup is done, it appears in the table with **Name**, **Size** and under **Created** when it was created. The backup's checksum is also shown below its name.

> [!TIP]
> Always create a backup before major changes such as a version change, new mods or a reinstall. That way, you can go back to the previous state at any time.

Right after a backup, you cannot create the next one immediately. If you try anyway, the message "Backup cooldown active" appears with the remaining waiting time.

## Backup slots

At the top of the **Backups** page, you can see how many backups you can still create, e.g. "5 of 5 backups left". If the slots are not enough, you can book more via **Add backup slots**. This opens the **Change Resources** dialog, where you set the number of backup slots. Learn more in [Change Resources](/tutorials/gameserver/change-resources).

If you have many backups, the **Search backups...** field helps you find a specific one quickly.

## When all slots are used

If all backup slots are used, the **Create Backup** dialog shows the hint "You have reached the maximum number of backups" with the count, e.g. (5/5). You then have two options:

- **Delete an old backup yourself:** Delete a backup you no longer need and then create the new one.
- **Use auto cleanup:** Enable the **Auto cleanup** option in the dialog. The oldest backup that is not locked is then deleted as soon as the new backup has completed successfully.

!["Create Backup" dialog with all slots in use, showing the note "You have reached the maximum number of backups (5/5)" and the "Auto cleanup" option highlighted](images/03-alle-plaetze-belegt.en.webp)

Locked backups are never deleted by auto cleanup. If all backups are locked, the message "All backups are locked" appears and no new backup is created.

If a backup was deleted automatically recently, a note below the table tells you which backup it was, together with a link to **Schedules**.

> [!CAUTION]
> Auto cleanup permanently deletes your oldest backup. Lock backups you must not lose via **Lock** beforehand.

## Manage backups

Each row in the table has a menu (**…**) on the right. It offers the following actions:

| Action | Description |
|--------|-------------|
| **Download** | Downloads the backup to your PC. |
| **Restore** | Resets your server to the state of the backup. |
| **Lock** / **Unlock** | Protects an important backup from deletion or removes the protection again. Locked backups show a lock icon. |
| **Delete** | Removes the backup permanently. For locked backups, **Delete** is grayed out. |

**Download** and **Restore** are only available once the backup has completed successfully. If a backup failed, you can only delete it.

## Restore a backup

1. **Open the menu**\
   In the row of the backup you want, click the menu (**…**).

2. **Choose restore**\
   Click **Restore**. The **Restore Backup** dialog opens and shows you once more which backup you are restoring your server from.

   ![Backup list with the menu of the backup "Wöchentliches Backup" open and the "Restore" entry highlighted](images/04-backup-wiederherstellen-menue.en.webp)

3. **Check the existing-files option**\
   The option **Delete existing files before restoring** is enabled by default. It removes all existing server files before the backup is applied, so no old files are left behind.

   !["Restore Backup" dialog with the enabled option "Delete existing files before restoring" (1) and the "Restore" button (2)](images/05-backup-wiederherstellen-dialog.en.webp)

4. **Start the restore**\
   Click **Restore** to start, or **Cancel** to leave everything as it is.

Your server is stopped for this. During the restore you see "Restoring your backup" with the steps **Download backup** and **Restore files**.

> [!WARNING]
> The dialog points out that the current server state will be completely overwritten and cannot be recovered. Any changes you made after the backup was created will be lost. If needed, create a new backup of the current state first.

If the message "Your server was busy with another operation" appears, nothing was restored. Wait until the other operation has finished and then try again.

## Delete a backup

1. **Open the menu**\
   In the row of the backup, click the menu (**…**) and choose **Delete**. If the backup is locked, unlock it first via **Unlock**.

2. **Confirm deletion**\
   The **Delete Backup** dialog asks whether you really want to delete the backup. Click **Delete** to remove it, or **Cancel**.

> [!IMPORTANT]
> This action cannot be undone. Lock important backups via **Lock** so they cannot be deleted by accident.

## Automatic backups

You don't always have to create backups by hand. Under **Schedules**, you can have your server create a backup automatically on a regular basis, e.g. every night. If all backup slots are used, a scheduled backup fails, unless you set the schedule to delete old backups automatically. Learn how in [Set Up Scheduled Tasks](/tutorials/gameserver/set-up-scheduled-tasks).

> [!TIP]
> Switching instances also needs a free backup slot. Learn more in [Use Instances](/tutorials/gameserver/use-instances).
