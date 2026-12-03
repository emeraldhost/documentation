---
slug: "change-branch"
language: "en"
title: "How to Change the Branch on Your Valheim Server"
description: "Change the branch on a Valheim server"
tags: []
date: "2026-02-25"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["valheim"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Branch"
sort: 6
related: ["gameserver/valheim/add-mods", "gameserver/valheim/add-savegame", "gameserver/valheim/change-backup-settings", "gameserver/valheim/change-server-name"]
---

You can change the branch of your server to use an older version of Valheim.

## Available branches

| Branch | Description |
|--------|-------------|
| `public` | Official default branch |
| `default_old` | Last stable build before the latest version |
| `default_pre1_0` | Last stable build before Valheim 1.0 (version 0.221.12) |
| `default_preml` | Last stable build before the Mistlands update |
| `default_precta` | Last stable build before the Call-To-Arms update |
| `default_prebw` | Last stable build before the Bog Witch update |
| `default_preal` | Last stable build before the Ashlands update |

> [!NOTE]
> You can find all available branches on [SteamDB](https://steamdb.info/app/896660/depots/).

## Keep playing a world on the version before Valheim 1.0

The `default_pre1_0` branch lets you keep playing your world on the last version before Valheim 1.0. Your players also have to select the `default_pre1_0` branch in Steam, because Valheim 1.0 cannot connect to this version.

> [!WARNING]
> If your server has already saved your world with Valheim 1.0, it cannot load that world on this branch and creates a new world instead. In this case, change the branch first and only then restore the backup from before the switch to 1.0, see [Backups from before Valheim 1.0](/tutorials/gameserver/valheim/restore-automatic-backup#backups-from-before-valheim-1-0). If the server loads the backup while it is still on Valheim 1.0, it converts the world again the first time it saves.

## Change branch

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter branch**\
   Switch to **Expert mode** and enter the desired branch in the **Steam beta branch** field in the **Server** section (at most 30 characters). Save the setting.

   > [!TIP]
   > To return to the default branch, leave the field empty.

4. **Check automatic updates**\
   In the **Server** section, check that **Automatic updates** is turned on (default). Only then does your server download the version of the entered branch on start.

5. **Back up your world**\
   As a precaution, create a [backup](/tutorials/gameserver/valheim/create-backup) first or download your world ([Download savegame](/tutorials/gameserver/valheim/download-savegame)).

6. **Restart the server**\
   Restart your server. On start, it downloads the version of the new branch. If the last start was less than five minutes ago, it skips the update; in that case, restart it again a few minutes later.

> [!WARNING]
> The **Config Editor** has no field for a beta password. You therefore cannot use branches that are protected by a password.

> [!IMPORTANT]
> Your players have to select the same branch in Steam, otherwise they cannot join your server.
