---
slug: "kick-ban-players"
language: "en"
title: "How to Kick and Ban Players on Your BeamMP Server"
description: "Kick and ban players on a BeamMP server"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["beammp"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Kick & Ban Players"
sort: 15
related: ["gameserver/beammp/enable-chat-logging", "gameserver/beammp/enable-private-mode", "gameserver/beammp/join-server", "gameserver/beammp/set-auth-key"]
---

You kick players using the server console. The BeamMP server itself has no command to ban players: you manage bans with a server-side Lua plugin.

## Kick or ban players via the server console

1. **Open the server console**\
   Open the console of your server via the dashboard.

2. **Kick a player**\
   Use the following command, optionally with a reason:

   ```text
   kick <Name> <Reason>
   ```

> [!NOTE]
> A kicked player can rejoin the server immediately. To exclude players permanently, install a Lua plugin with a ban feature, see [Add Admin](/tutorials/gameserver/beammp/add-admin). Its commands depend on the plugin.

## Command overview

| Command | Description |
|---------|-------------|
| `kick <Name>` | Kick a player from the server |
| `kick <Name> <Reason>` | Kick a player and give a reason |
