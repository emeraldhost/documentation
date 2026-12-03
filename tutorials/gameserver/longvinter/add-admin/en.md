---
slug: "add-admin"
language: "en"
title: "How to Add an Admin to Your Longvinter Server"
description: "Add an admin to a Longvinter server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["longvinter"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Admin"
sort: 1
related: ["gameserver/longvinter/add-savegame", "gameserver/longvinter/create-backup", "gameserver/longvinter/download-savegame", "gameserver/longvinter/join-server"]
---

You set the admins of your Longvinter server in the **Config Editor** of the dashboard. What you enter is the player's **EOS Account ID** – a 32-character string of digits and lowercase letters.

> [!IMPORTANT]
> In the `Game.ini` the key is called `AdminSteamID`, but it still expects the **EOS Account ID** and **not** the SteamID64. That is why the field in the **Config Editor** does not accept a 17-digit SteamID64.

## Find the EOS Account ID

1. **Start Longvinter**\
   Launch Longvinter on your PC.

2. **Open the settings**\
   Open **Options** in the main menu.

3. **Read the ID**\
   Switch to the **General** tab and scroll down. Your **EOS Account ID** is listed there – copy it.

> [!TIP]
> Every player can look up their own EOS Account ID this way and send it to you. Without that ID you cannot make anyone an admin. If you already are an admin, you can also copy a player's EOS ID in game by right-clicking that player.

## Add the admin

1. **Open the dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter the EOS Account ID**\
   In the **General** section, enter the ID in the **Admins (EOS IDs)** field:

   ```text
   000000000000000000000000aaaaaaaa
   ```

4. **Restart the server**\
   Save the setting and restart your server. Admin rights are only read on server start.

> [!WARNING]
> Do not add admins directly in the `Game.ini`. The dashboard rewrites the key `AdminSteamID` on every server start with the value from the **Admins (EOS IDs)** field, so a change in the file gets lost.

## Add multiple admins

Multiple admins go into the same field, separated by **exactly one space**:

```text
000000000000000000000000aaaaaaaa 000000000000000000000000bbbbbbbb
```

> [!WARNING]
> Do **not** separate the IDs with commas or line breaks. The field only accepts IDs separated by a space.

## Open the admin panel in the game

1. **Join the server**\
   Connect to your server – see [Join Server](/tutorials/gameserver/longvinter/join-server).

2. **Open the menu**\
   Press `ESC` in the game.

3. **Open the admin panel**\
   Click on **Admin panel** in the top left. The entry only appears if your EOS Account ID is stored correctly.

> [!NOTE]
> If the **Admin panel** is not shown, check the ID in the **Admins (EOS IDs)** field for typos and restart the server.

> [!TIP]
> To learn how to remove players from your server as an admin, see [Kick & Ban Players](/tutorials/gameserver/longvinter/kick-ban-players).
