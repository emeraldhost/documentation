---
slug: "enable-battleye"
language: "en"
title: "How to Enable or Disable BattlEye on Your Conan Exiles Server"
description: "Enable or disable BattlEye on a Conan Exiles server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["conan-exiles"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Enable BattlEye"
sort: 11
related: ["gameserver/conan-exiles/create-backup", "gameserver/conan-exiles/download-savegame", "gameserver/conan-exiles/enable-pvp", "gameserver/conan-exiles/enable-vac"]
---

You set BattlEye in the `ServerSettings.ini` file. The **Config Editor** has no field of its own for it.

> [!WARNING]
> BattlEye does not run reliably on this server. We recommend keeping BattlEye turned off.

> [!TIP]
> You can also edit the file using an FTP program. Here you will find instructions on how to [establish an SFTP connection](/tutorials/gameserver/establish-sftp-connection).

1. **Stop the server**\
   Stop your server via the dashboard. The server writes its settings back to the file when it shuts down, so a change made while it is running would be lost.

2. **Open the file**\
   Open the `ServerSettings.ini` file in the **File Manager**.
   - Path: `ConanSandbox/Saved/Config/WindowsServer/ServerSettings.ini`

   The file is created on the first start of your server.

3. **Configure BattlEye**\
   In the `[ServerSettings]` section, set the `IsBattlEyeEnabled` entry to the desired value. If the entry is missing, add it:

   ```ini
   [ServerSettings]
   IsBattlEyeEnabled=False
   ```

   | Value | Description |
   |-------|-------------|
   | `True` | BattlEye enabled |
   | `False` | BattlEye disabled (default) |

4. **Start the server**\
   Save the file and start your server.

> [!NOTE]
> When BattlEye is enabled, all players must have BattlEye installed to join the server.
