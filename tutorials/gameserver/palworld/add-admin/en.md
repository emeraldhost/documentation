---
slug: "add-admin"
language: "en"
title: "How to Add an Admin on Your Palworld Server"
description: "Add an admin on a Palworld server"
tags: []
date: "2026-02-28"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["palworld"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Admin"
sort: 1
related: ["gameserver/palworld/broadcast-message", "gameserver/palworld/adjust-hunger-stamina", "gameserver/palworld/change-day-night-speed", "gameserver/palworld/change-drop-rate"]
---

You can grant admin rights to yourself and other players using an admin password.

## Set Admin Password

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the admin password**\
   On the left under **Settings**, click the **General** category. There you find the **Admin password** field.

3. **Set the admin password**\
   Enter the admin password you want. Only letters, digits, `-` and `_` are allowed. A default password is set out of the box, so be sure to change it.

4. **Review and save**\
   Click **Review and save**. If your server is running, choose **Restart** under **When saving** in the **Save changes** dialog and confirm with **Stop, save and start**.

> [!WARNING]
> Do not set the admin password directly in the `PalWorldSettings.ini`, as it will be overwritten by the dashboard on the next server start.

## Log in as admin

1. **Join the server**\
   Join your server.

2. **Open chat**\
   Press `Enter` to open the chat.

3. **Admin login**\
   Enter the following command:

   ```text
   /AdminPassword YourAdminPassword
   ```

> [!NOTE]
> The admin login only lasts for the current session. After reconnecting you need to enter the command again.

> [!TIP]
> Only share the admin password with trusted players. Anyone with the password can grant themselves admin rights.
