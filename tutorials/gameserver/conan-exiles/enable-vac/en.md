---
slug: "enable-vac"
language: "en"
title: "How to Enable or Disable VAC on Your Conan Exiles Server"
description: "Enable or disable VAC on a Conan Exiles server"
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
short_title: "Enable VAC"
sort: 13
related: ["gameserver/conan-exiles/enable-battleye", "gameserver/conan-exiles/enable-pvp", "gameserver/conan-exiles/join-server", "gameserver/conan-exiles/kick-ban-players"]
---

You set VAC (Valve Anti-Cheat) in the `ServerSettings.ini` file. The **Config Editor** has no field of its own for it. When VAC is on, players with a VAC ban cannot join your server.

> [!TIP]
> You can also edit the file using an FTP program. Here you will find instructions on how to [establish an SFTP connection](/tutorials/gameserver/establish-sftp-connection).

1. **Stop the server**\
   Stop your server via the dashboard. The server writes its settings back to the file when it shuts down, so a change made while it is running would be lost.

2. **Open the file**\
   Open the `ServerSettings.ini` file in the **File Manager**.
   - Path: `ConanSandbox/Saved/Config/WindowsServer/ServerSettings.ini`

   The file is created on the first start of your server.

3. **Configure VAC**\
   In the `[ServerSettings]` section, set the `IsVACEnabled` entry to the desired value. If the entry is missing, add it:

   ```ini
   [ServerSettings]
   IsVACEnabled=True
   ```

   | Value | Description |
   |-------|-------------|
   | `True` | VAC enabled (default) |
   | `False` | VAC disabled |

4. **Start the server**\
   Save the file and start your server.
