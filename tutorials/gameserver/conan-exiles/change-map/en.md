---
slug: "change-map"
language: "en"
title: "How to Change the Map on Your Conan Exiles Server"
description: "Step-by-step instructions on how to change the map on your Conan Exiles server."
tags: []
date: "2026-01-08"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["conan-exiles"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Map"
sort: 4
related: ["gameserver/conan-exiles/add-mods", "gameserver/conan-exiles/add-savegame", "gameserver/conan-exiles/change-max-players", "gameserver/conan-exiles/change-server-community"]
---

> [!IMPORTANT]
> Since Conan Exiles Enhanced (the default version since 05.05.2026) there is exactly one world per server. The Isle of Siptah is part of the Exiled Lands, there is no separate Isle of Siptah map any more. On the current version you therefore do not need to and cannot change the map.

The map choice below only applies to the old version of the game (Legacy). You switch to it by entering `conan-exiles-legacy` in the **Steam beta branch** field in the dashboard in the **Config Editor** in **Expert mode** and then reinstalling your server. If you leave the field empty and reinstall, you return to the regular version.

> [!TIP]
> You can also edit the files using an FTP program. Here you will find instructions on how to [establish an SFTP connection](/tutorials/gameserver/establish-sftp-connection).

> [!WARNING]
> When changing the map, all save data and buildings will be lost! Create a backup beforehand if you want to return to the old map later.

## Available Maps

These maps are available in the old version (Legacy):

| Map | Value |
|-----|-------|
| **Exiled Lands** | `/Game/Maps/ConanSandbox/ConanSandbox` |
| **Isle of Siptah** | `/Game/DLC_EXT/DLC_Siptah/Maps/DLC_Isle_of_Siptah` |

> [!NOTE]
> The "Isle of Siptah" map requires the DLC of the same name.

## Steps

1. **Stop server**\
   Stop your server in the dashboard.

2. **Open Engine.ini**\
   Navigate to the file `Engine.ini` in the file browser. Path: `ConanSandbox/Saved/Config/WindowsServer/Engine.ini`

3. **Add entry**\
   Add the following entry:

   ```ini
   [/Script/EngineSettings.GameMapsSettings]
   ServerDefaultMap=/Game/DLC_EXT/DLC_Siptah/Maps/DLC_Isle_of_Siptah
   ```

4. **Restart server**\
   Save the file and restart your server.
