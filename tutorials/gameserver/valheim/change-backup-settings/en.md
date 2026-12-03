---
slug: "change-backup-settings"
language: "en"
title: "How to Change the Backup Settings on Your Valheim Server"
description: "Change backup settings on a Valheim server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["valheim"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Backup Settings"
sort: 7
related: ["gameserver/valheim/add-savegame", "gameserver/valheim/change-branch", "gameserver/valheim/change-server-name", "gameserver/valheim/create-backup"]
---

You can configure how often the server saves your world and how many automatic world backups it creates.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Adjust backup settings**\
   Adjust the following fields in the **Saving and backups** section:

   | Field | Description | Default |
   |-------|-------------|---------|
   | **Save every** | How often the world is saved automatically, in seconds (`60` to `86400`). This is not the time between backups. | `1800` (30 minutes) |
   | **Kept world backups** | How many automatic world backups the server keeps (`0` to `100`). Once the number is reached, the oldest backup is deleted. | `4` |
   | **First backup after** (Expert mode) | After this many seconds the server creates the first automatic backup | `7200` (2 hours) |
   | **Further backups every** (Expert mode) | Time between further automatic backups, in seconds | `43200` (12 hours) |

   You only see fields marked (Expert mode) after switching to **Expert mode** in the **Config Editor**.

4. **Restart the server**\
   Save the settings and restart your server.

> [!NOTE]
> The server stores the automatic backups as separate folders in the directory `/.config/unity3d/IronGate/Valheim/worlds_local/`, right next to your world. To learn how to restore one of them, see [Restore an automatic backup](/tutorials/gameserver/valheim/restore-automatic-backup).
