---
slug: "reinstall-or-update-server"
language: "en"
title: "How to Reinstall or Update Your Game Server"
description: "Reinstall a game server from scratch or only update its server files, what gets deleted and what is kept"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Reinstall or Update"
sort: 11
related: ["gameserver/create-backup", "gameserver/use-instances", "gameserver/understand-startup-errors", "gameserver/minecraft/change-version"]
---

With **Reinstall Server** you reset your game server to a fresh state, for example when it no longer runs cleanly after many changes. For some games there is also **Update Server**: it only downloads the game's current server files again, and your data is kept.

> [!WARNING]
> A reinstallation deletes all files of your server, which means worlds, configs, plugins and mods. This cannot be undone. Create a [backup](/tutorials/gameserver/create-backup) first.

## Reinstall or update?

| Action | What happens | Your data |
| --- | --- | --- |
| **Reinstall Server** | All files are deleted, then the game is set up from scratch. | is permanently lost |
| **Update Server** | Only the game's current server files are downloaded again. | data, worlds and settings are kept |

Choose **Update Server** if you only need the latest version of the server files. **Reinstall Server** is the right choice when you really want to start from zero.

## Prerequisites

- You need the team permission **Reinstall Server**. It covers both actions. Without it, the entry is greyed out. To learn how roles work, see [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).
- Your server is not expired or suspended. In those cases both actions are locked.
- No other operation is running on the server, for example an installation, an instance switch or a backup restore.

## Create a backup

Before you reinstall or update anything, it is best to back up the current state. The dialog recommends this as well.

1. **Open backups**\
   Open your server's dashboard and click **Backups** in the left sidebar.

2. **Create a backup**\
   Click **Create Backup**, enter a name, e.g. "Before reinstall", and confirm.

3. **Wait for it to finish**\
   Wait until the backup is complete in the list before you continue.

You find all details in [Create Backup](/tutorials/gameserver/create-backup).

## Reinstall the server

1. **Open the actions**\
   Open your server's dashboard and click the **Actions** dropdown at the top right of the header.

2. **Choose reinstall**\
   Select **Reinstall Server**. The **Reinstall Server** dialog opens and warns you that all data will be permanently lost.

   ![Open "Actions" dropdown with the "Reinstall Server" entry highlighted](images/01-aktionen-server-neu-installieren.en.webp)

3. **Confirm**\
   Click **Yes, reinstall** to start, or **Cancel** to change nothing.

   !["Reinstall Server" dialog with the data loss warning and the "Yes, reinstall" button highlighted](images/02-neu-installieren-bestaetigen.en.webp)

4. **Wait for the installation**\
   Instead of the usual page you now see "Your server is being reinstalled". This usually takes a few minutes. As soon as everything is done, the page continues on its own.

The team owner also receives a notification about the reinstallation. You choose which notifications you get in [Manage notifications](/tutorials/general/account/manage-notifications).

> [!TIP]
> If you only want to go back to an earlier state, a reinstallation is usually not necessary. Restore a backup instead, as described in [Create Backup](/tutorials/gameserver/create-backup).

## Update the server

**Update Server** is only available for games where we offer this action. If you do not find the entry in the **Actions** dropdown, it is not available for your game.

1. **Open the actions**\
   Open your server's dashboard and click the **Actions** dropdown in the header.

2. **Choose update**\
   Select **Update Server**. The **Update Server** dialog explains that only the current server files are downloaded again.

3. **Confirm**\
   Click **Yes, update**.

   !["Update Server" dialog explaining that only the current server files are downloaded again, with the "Yes, update" button highlighted](images/03-server-aktualisieren-bestaetigen.en.webp)

4. **Wait for the update**\
   You see "Your server is being updated". This also usually takes a few minutes.

> [!NOTE]
> The dialog recommends a backup for updates as well, in case something goes wrong. This applies especially if you use mods or plugins that may not fit a new game version yet.

## If the installation fails

If the setup does not work, the dashboard shows "The installation did not work". You then have two options:

- Start the reinstallation again via **Actions** → **Reinstall Server**.
- Click **Contact support** if it fails repeatedly. The button only appears with the team permission **Create Tickets**. If it is missing, open a [support ticket](/tutorials/general/create-support-ticket) or let your team's owner know.

If **Continue to server** is shown, it takes you back to the dashboard.

!["The installation did not work" notice in the management with the highlighted "Contact support" and "Continue to server" buttons](images/04-installation-fehlgeschlagen.en.webp)

If the server cannot start the reinstallation right now, you see "The server cannot be reinstalled right now. Please try again in a moment." Wait a moment and try again.

## Other ways to a fresh state

Depending on your goal, there are better tools than a full reinstallation:

- **Start a new world:** For many games you only reset the world and keep everything else, see [Manage worlds and saves](/tutorials/gameserver/manage-worlds).
- **Change the Minecraft version:** For Minecraft Java Edition you use **Change Version**, see [Change version](/tutorials/gameserver/minecraft/change-version).
- **Another game or a second installation:** Instances give you several installations on one server, see [Use instances](/tutorials/gameserver/use-instances).

If your server does not start after the reinstallation, [Understand startup errors](/tutorials/gameserver/understand-startup-errors) helps you further. If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
