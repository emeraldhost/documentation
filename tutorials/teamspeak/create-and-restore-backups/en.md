---
slug: "create-and-restore-backups"
language: "en"
title: "How to Create and Restore Backups of Your TeamSpeak Server"
description: "Create, restore and delete backups of your TeamSpeak server with channels, permissions and server groups, and have them created automatically"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "teamspeak"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Create Backups"
sort: 5
related: ["teamspeak/reinstall-server", "teamspeak/overview-and-settings", "general/billing/upgrade-or-downgrade", "teamspeak/set-up-scheduled-tasks"]
---

A **backup** saves the current state of your TeamSpeak server as a so-called snapshot, a point-in-time copy with channels, permissions and server groups. If something goes wrong after a change, you reset your server to this state with a few clicks. You can create backups by hand or have them created automatically on a schedule.

## Prerequisites

- In your team, you have the **Backups** permission.
- For automatic backups, you also need the **Scheduled Tasks** permission.

## Create a backup

1. **Open the dashboard**\
   Open the dashboard of your TeamSpeak server.

2. **Open backups**\
   In the left sidebar, click **Backups**.

   ![Sidebar of the TeamSpeak server with the "Management" group and the "Backups" entry highlighted (1)](images/02-backups-oeffnen.en.webp)

3. **Create a new backup**\
   Click **Create Backup**. The **Create Backup** dialog opens.

   ![Backup list with two backups and the "Create Backup" button highlighted (1)](images/03-backup-erstellen.en.webp)

4. **Name the backup**\
   Enter a name in the **Backup Name** field that helps you recognize the backup later, e.g. "Before channel rework".

   !["Create Backup" dialog with the backup name "Before reorganizing the channels" (1) and the "Create" button highlighted (2)](images/04-backup-benennen.en.webp)

5. **Start the backup**\
   Click **Create**. The backup then appears in the table with **Name**, **Size** and under **Created** when it was created.

> [!TIP]
> Create a backup before major changes to channels, groups or permissions and before every reinstall. That way, you can go back to the previous state at any time.

## Backup slots

How many backups you can create depends on your package. At the top of the **Backups** page, you see how many slots are still free, e.g. "3 of 5 backups left". If the slots are not enough, click **Add backup slots**. This opens the **Change Resources** dialog, where you book more backup slots. You see the price there before you confirm. You only see the button if you may change resources (reserved for the team owner) and your package offers more backup slots. Learn more in [Upgrade or downgrade](/tutorials/general/billing/upgrade-or-downgrade).

![Header of the "Backups" page with the hint "3 of 5 backups left" highlighted (1), the slot bar next to it, and the "Add backup slots" button (2)](images/05-backup-plaetze.en.webp)

### When all slots are used

If all slots are used, the **Create Backup** dialog shows a notice such as "You have 5 of 5 backups. To create a new backup, an old one must be deleted." You then have two options:

- **Automatically delete oldest backup**\
  Tick this option. As soon as the new backup is done, your oldest backup is deleted. If the new backup fails, the old one is kept.
- **Free up space by hand**\
  First delete a backup you no longer need, or, as the team owner, book more slots via **Add backup slots** if your package offers them.

!["Create Backup" dialog with all slots used, the notice "You have 5 of 5 backups" and the option "Automatically delete oldest backup" highlighted (1)](images/06-alle-plaetze-belegt.en.webp)

Without the tick and without a free slot, no new backup is created.

> [!WARNING]
> Backups of your TeamSpeak server cannot be locked. With **Automatically delete oldest backup**, the oldest backup is always deleted, even if it matters to you. Check which one that is first.

## Restore a backup

1. **Open the menu**\
   In the row of the backup you want, click the menu (**…**) on the right.

2. **Choose restore**\
   Click **Restore**. The **Restore Backup** dialog opens and shows you once more which backup you are restoring your server from.

   ![Backup list with the menu of the backup "Before reorganizing the channels" open and the "Restore" entry highlighted (1)](images/07-backup-wiederherstellen.en.webp)

3. **Start the restore**\
   Click **Restore** to start, or **Cancel** to leave everything as it is.

> [!CAUTION]
> The dialog points out that the current server state will be completely overwritten and cannot be recovered. Everything you changed after the backup was created is lost. If needed, create a new backup of the current state first.

The number of slots you currently have booked stays the same after the restore, even if the backup comes from a time with more or fewer slots.

## Delete a backup

1. **Open the menu**\
   In the row of the backup, click the menu (**…**) on the right and choose **Delete**.

2. **Confirm deletion**\
   The **Delete Backup** dialog asks whether you really want to delete the backup. Click **Delete** to remove it, or **Cancel**.

> [!IMPORTANT]
> The backup is deleted permanently. This action cannot be undone.

## Automatic backups

Under **Scheduled Tasks**, you have your server create a backup automatically on a regular basis, e.g. every night.

1. **Open scheduled tasks**\
   In the left sidebar, click **Scheduled Tasks**.

2. **Create a schedule**\
   Click **Create schedule**.

3. **Choose the backup action**\
   Under **Action**, choose **Backup**. Under **Backup slots**, you see how many slots are already used.

   !["Create schedule" wizard with the action "Backup", the "Backup slots" display (1) and the enabled option "Auto-cleanup old backups" (2) highlighted](images/08-automatische-backups.en.webp)

4. **Auto-cleanup old backups**\
   The **Auto-cleanup old backups** option is already switched on for a new backup schedule. If all slots are used, the oldest backup is then deleted. Click **Next**.

5. **Set the schedule and save**\
   Set when and how often the backup should run, click **Next** and check your settings in the **Overview**. Click **Save schedule**.

Automatic backups appear in the list with the name `Schedule: <schedule name>`. If the automatic cleanup has deleted an old backup, a notice below the table tells you, e.g. "To make room for new backups, … was deleted 2 hours ago."

> [!WARNING]
> If you switch **Auto-cleanup old backups** off, no new backup is created when all slots are used, and the run fails.

Besides backups, you can also schedule starting, stopping and restarting your server under **Scheduled Tasks**. To learn how, see [Set up scheduled tasks](/tutorials/teamspeak/set-up-scheduled-tasks).

## Backups and reinstalling

We store your backups separately from your TeamSpeak server. That is why they are kept during a reinstall, and you can restore an earlier state afterwards. Learn more in [Reinstall your TeamSpeak server](/tutorials/teamspeak/reinstall-server).

> [!TIP]
> If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
