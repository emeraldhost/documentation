---
slug: "set-server-password"
language: "en"
title: "How to Set a Password on Your Palworld Server"
description: "Set a password on a Palworld server"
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
short_title: "Set Server Password"
sort: 32
related: ["gameserver/palworld/kick-ban-players", "gameserver/palworld/reset-world", "gameserver/palworld/restore-automatic-backup", "gameserver/palworld/upload-savegame"]
---

You can protect your server with a password so that only players with the password can join.

1. **Open the Config Editor**\
   Open your server's dashboard and click **Config Editor** in the left sidebar.

2. **Find the server password**\
   On the left under **Settings**, click the **General** category. There you find the **Server password** field.

3. **Set password**\
   Enter the password you want. Only letters, digits, `-` and `_` are allowed.

4. **Review and save**\
   Click **Review and save**. If your server is running, choose **Restart** under **When saving** in the **Save changes** dialog and confirm with **Stop, save and start**.

> [!TIP]
> To remove the password and make the server public again, clear the **Server password** field and save.

> [!WARNING]
> Do not set the server password directly in the `PalWorldSettings.ini`, as it will be overwritten by the dashboard on the next server start.
