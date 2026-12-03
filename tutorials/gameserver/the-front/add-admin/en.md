---
slug: "add-admin"
language: "en"
title: "How to Add an Admin to Your The Front Server"
description: "Add an admin to a The Front server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["the-front"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Admin"
sort: 1
related: ["gameserver/the-front/add-savegame", "gameserver/the-front/create-backup", "gameserver/the-front/download-savegame", "gameserver/the-front/join-server"]
---

Admins on a The Front server are added by their **SteamID64** – a 17-digit number starting with `7656`. You enter them in the dashboard in the **Config Editor**.

> [!TIP]
> Here you can find a guide on how to find your [SteamID64](/tutorials/gameserver/steamid64-find-out).

> [!IMPORTANT]
> An admin added this way automatically receives the highest GM level (level 25).

## Add an admin in the dashboard

1. **Open the dashboard**\
   Open the **dashboard** of your server and switch to the **Config Editor**.

2. **Enter the admin IDs**\
   Under **Admins and protection**, enter your SteamID64 in the **Server admins** list. For several admins, add a separate entry for each SteamID64.

3. **Restart the server**\
   Save the change and restart your server. The admin list is only read when the server starts.

> [!NOTE]
> The dashboard passes the list to your server as the startup parameter `-ServerAdminAccounts` on every start. You do not need to create or edit a configuration file for this.

## Use admin rights in the game

1. **Join the server**\
   Join your server, see [Join Server](/tutorials/gameserver/the-front/join-server).

2. **Open the admin menu**\
   Press `Shift` + `G`. The admin menu opens, and you run the admin commands from there.

3. **Run a command**\
   Enter the desired command, for example:

   ```text
   AddGM 76561198012345678 25
   ```

> [!TIP]
> **Console**\
> Alternatively you can open the console with the `` ` `` or `~` key – on an English keyboard the key to the left of the `1`. If the key does not react, switch your keyboard layout to English.

## Manage admins in the game

Once you are an admin you can grant admin rights to others directly in the game – no server restart required:

| Command | Description |
|---------|-------------|
| `AddGM <SteamID64> <GM level>` | Make a player an admin. The highest level is `25`. |
| `RemoveGM <SteamID64>` | Revoke admin rights |
| `ToggleGMTitleShow 0` | Hide the admin tag in the game |
| `ToggleGMTitleShow 1` | Show the admin tag in the game |

> [!NOTE]
> Whether your admin title is visible to other players is additionally controlled in the dashboard in the **Config Editor** under **Admins and protection** with the **Show admin title** setting (default: off). It sets the startup parameter `-IsShowGmTitle`.

> [!TIP]
> To learn how to remove players from your server as an admin, see [Kick & Ban Players](/tutorials/gameserver/the-front/kick-ban-players).
