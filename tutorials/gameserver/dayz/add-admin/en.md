---
slug: "add-admin"
language: "en"
title: "How to Add an Admin to Your DayZ Server"
description: "Add an admin to a DayZ server"
tags: []
date: "2026-04-08"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["dayz"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Admin"
sort: 1
related: ["gameserver/dayz/add-mods", "gameserver/dayz/add-savegame", "gameserver/dayz/adjust-loot", "gameserver/dayz/change-map"]
---

You can log in as admin on your server by setting an admin password in the dashboard.

## Set admin password

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Set admin password**\
   Enter your desired password in the **Admin password** field in the **General** section.

4. **Restart the server**\
   Save the setting and restart your server.

## Log in as admin

1. **Join the server**\
   Join your DayZ server.

2. **Open chat**\
   Press `Enter` to open the chat.

3. **Admin login**\
   Enter the following command:

   ```text
   #login YourAdminPassword
   ```

> [!NOTE]
> The admin login is only valid for the current session. After reconnecting, you need to enter the command again.

> [!TIP]
> Only share the admin password with trusted players. Anyone with the password can grant themselves admin rights.
