---
slug: "set-server-owner"
language: "en"
title: "How to Set the Server Owner on Your Astroneer Server"
description: "Set the server owner on an Astroneer server"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["astroneer"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Set Server Owner"
sort: 5
related: ["gameserver/astroneer/change-server-name", "gameserver/astroneer/create-backup", "gameserver/astroneer/join-server", "gameserver/astroneer/set-server-password"]
---

The server owner determines which Steam account receives administrator rights on the server. Enter the owner's Steam name and SteamID64: the SteamID64 lets the server recognize the owner for sure, even if another player has the same name.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter the Steam name**\
   In the **General** group, enter the owner's Steam name in the **Owner (Steam name)** field.

4. **Enter the SteamID64**\
   Enter the owner's 17 digit [SteamID64](/tutorials/gameserver/steamid64-find-out) in the **Owner (SteamID64)** field.

5. **Restart the server**\
   Save the settings and restart your server.

> [!NOTE]
> Admin rights are assigned to the first person who connects with the specified name.
