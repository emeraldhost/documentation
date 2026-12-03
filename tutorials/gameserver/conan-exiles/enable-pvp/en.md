---
slug: "enable-pvp"
language: "en"
title: "How to Enable or Disable PvP on Your Conan Exiles Server"
description: "Enable or disable PvP on a Conan Exiles server"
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
short_title: "Enable PvP"
sort: 12
related: ["gameserver/conan-exiles/download-savegame", "gameserver/conan-exiles/enable-battleye", "gameserver/conan-exiles/enable-vac", "gameserver/conan-exiles/join-server"]
---

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Configure PvP**\
   In the **PvP and raids** section, set the **PvP** switch:

   | Switch | Description |
   |-------|-------------|
   | **On** | PvP enabled – players can attack each other (default) |
   | **Off** | PvP disabled – players cannot attack each other (PvE) |

4. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> The switch is written to the `PVPEnabled` entry of `ServerSettings.ini` on every start. Changing it directly in the file therefore has no effect.
