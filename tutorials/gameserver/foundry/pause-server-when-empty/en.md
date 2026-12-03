---
slug: "pause-server-when-empty"
language: "en"
title: "How to Automatically Pause Your FOUNDRY Server When It Is Empty"
description: "Automatically pause a FOUNDRY server when it is empty"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["foundry"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Pause Server When Empty"
sort: 9
related: ["gameserver/foundry/create-backup", "gameserver/foundry/enable-server-list", "gameserver/foundry/join-server", "gameserver/foundry/set-server-password"]
---

With this setting, your server pauses the world while no player is online. Factories and time only keep running while someone plays. The option is on by default.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Set the option**\
   In the **World** group, set the **Pause while nobody is online** switch as desired and save the setting.

4. **Restart the server**\
   Restart your server for the change to take effect.

> [!NOTE]
> If you turn the option off, the world keeps running even when nobody is online. Factories then keep producing without players.
