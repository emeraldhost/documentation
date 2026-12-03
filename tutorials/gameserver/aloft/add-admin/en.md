---
slug: "add-admin"
language: "en"
title: "How to Add an Admin on an Aloft Server"
description: "Step-by-step instructions on how to add admins to your Aloft server"
tags: []
date: "2025-10-13"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["aloft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Admin"
sort: 2
related: ["gameserver/aloft/activate-private-islands", "gameserver/aloft/add-savegame", "gameserver/aloft/change-number-of-islands", "gameserver/aloft/change-server-name"]
---

In Aloft, you set admins by their SteamID64. This is a 17-digit number that starts with `7656119`. You can add up to 14 admins.

> [!TIP]
> Here you will find instructions on how to find out your [Steam64ID](/tutorials/gameserver/steamid64-find-out).

1. **Open the Config Editor**\
   Open the dashboard of your Aloft server and click **Config Editor** in the left sidebar.

2. **Find admins**\
   On the left under **Settings**, click the **General** category. There you find the **Admins** list.

3. **Enter Steam64ID**\
   Add your Steam64ID as a new entry to the list. For every further admin, add a separate entry.

4. **Review and save**\
   Click **Review and save**. If your server is running, choose **Restart** under **When saving** in the **Save changes** dialog and confirm with **Stop, save and start**. The admins are passed on at startup and only take effect after a restart.
