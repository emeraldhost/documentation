---
slug: "change-server-region"
language: "en"
title: "How to Change the Server Region on Your Conan Exiles Server"
description: "Change server region on a Conan Exiles server"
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
short_title: "Change Server Region"
sort: 8
related: ["gameserver/conan-exiles/change-server-community", "gameserver/conan-exiles/change-server-name", "gameserver/conan-exiles/create-backup", "gameserver/conan-exiles/download-savegame"]
---

The server region affects how your server is filtered in the server list. Choose a region to help players find a server near them.

You set the region in the `ServerSettings.ini` file. The **Config Editor** has no field of its own for it.

> [!TIP]
> You can also edit the file using an FTP program. Here you will find instructions on how to [establish an SFTP connection](/tutorials/gameserver/establish-sftp-connection).

1. **Stop the server**\
   Stop your server via the dashboard. The server writes its settings back to the file when it shuts down, so a change made while it is running would be lost.

2. **Open the file**\
   Open the `ServerSettings.ini` file in the **File Manager**.
   - Path: `ConanSandbox/Saved/Config/WindowsServer/ServerSettings.ini`

   The file is created on the first start of your server.

3. **Enter the region**\
   In the `[ServerSettings]` section, set the `serverRegion` entry to the desired value. If the entry is missing, add it:

   ```ini
   [ServerSettings]
   serverRegion=0
   ```

   | Value | Region |
   |-------|--------|
   | `0` | Europe (default) |
   | `1` | North America |
   | `2` | Asia |
   | `3` | Australia |
   | `4` | South America |
   | `5` | Japan |

4. **Start the server**\
   Save the file and start your server.
