---
slug: "additional-parameters"
language: "en"
title: "How to Set Additional Parameters on Your Insurgency: Sandstorm Server"
description: "Set additional launch parameters on an Insurgency: Sandstorm server"
tags: []
date: "2026-06-23"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["insurgency-sandstorm"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Additional Parameters"
sort: 5
related: ["gameserver/insurgency-sandstorm/add-mods", "gameserver/insurgency-sandstorm/add-mutators", "gameserver/insurgency-sandstorm/change-gamemode-settings", "gameserver/insurgency-sandstorm/change-map"]
---

The **Additional start parameters** field lets you pass extra options to the server on startup – for example to enable mods, an admin list or a map rotation. The field is empty until you enter something. The server name, server password, maximum players, start map, scenario, tokens and RCON password have their own fields in the **Config Editor**: enter them there, not as start parameters.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter parameters**\
   Switch to **Expert mode**, enter the desired parameters in the **Additional start parameters** field in the **Server and mods** group and save the setting. Separate several parameters with a space. Wrong entries can stop your server from starting.

4. **Restart the server**\
   Restart your server for the change to take effect.

## Commonly used parameters

| Parameter | Description |
|-----------|-------------|
| `-Mods` | Enables the mod system (mod.io) – see [Add Mods](/tutorials/gameserver/insurgency-sandstorm/add-mods) |
| `-ModDownloadTravelTo=<map>?Scenario=<scenario>` | Downloads the mods and then travels to the specified (modded) map |
| `-Mutators=<Name1,Name2>` | Enables mutators (required by some mods) |
| `-AdminList=Admins` | Loads the admin list `Admins.txt` – see [Add Admins](/tutorials/gameserver/insurgency-sandstorm/add-admins) |
| `-MapCycle=<file>` | Uses the specified map rotation file (without file extension) – see [Set Map Cycle](/tutorials/gameserver/insurgency-sandstorm/set-map-cycle) |

> [!NOTE]
> A full overview of all available parameters can be found in the official [Server Admin Guide](https://mod.io/g/insurgencysandstorm/r/server-admin-guide).
