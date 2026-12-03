---
slug: "join-server"
language: "en"
title: "How to Join Your Insurgency: Sandstorm Server"
description: "Join an Insurgency: Sandstorm server"
tags: []
date: "2026-06-23"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["insurgency-sandstorm"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Join Server"
sort: 15
related: ["gameserver/insurgency-sandstorm/create-backup", "gameserver/insurgency-sandstorm/enable-cheats", "gameserver/insurgency-sandstorm/kick-ban-players", "gameserver/insurgency-sandstorm/set-game-stats-token"]
---

## Find connection details

> [!NOTE]
> You can find the IP address and port of your server in the **dashboard** of your server under the overview.

## Via the community server browser

1. **Launch Insurgency: Sandstorm**\
   Start Insurgency: Sandstorm.

2. **Open the server browser**\
   Select **Play** in the main menu and then **Community Servers**.

3. **Search for server**\
   Search for your server's name or filter the list, e.g. by map or game mode.

4. **Join the server**\
   Select your server from the list and join it. If your server is password-protected, enter the password.

## Via the console (direct connect)

1. **Open the console**\
   In the main menu, press the `~` (tilde) key to open the console.

2. **Enter the connect command**\
   Enter the following command and replace the IP and port with your connection details:

   ```text
   open IP-Address:Port
   ```

   > [!TIP]
   > **Example**
   >
   > ```text
   > open 169.254.169.254:27102
   > ```

3. **Connect**\
   Confirm with `Enter` to join the server.

> [!NOTE]
> For your server to appear in the community server browser, a [Game Stats Token](/tutorials/gameserver/insurgency-sandstorm/set-game-stats-token) and a [GSL Token](/tutorials/gameserver/insurgency-sandstorm/set-gsl-token) must be set.
