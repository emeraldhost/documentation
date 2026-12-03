---
slug: "change-server-version"
language: "en"
title: "How to Change the Server Version on Your BeamMP Server"
description: "Change BeamMP server version on a BeamMP server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["beammp"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Server Version"
sort: 9
related: ["gameserver/beammp/change-server-description", "gameserver/beammp/change-server-name", "gameserver/beammp/create-backup", "gameserver/beammp/download-savegame"]
---

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Switch to expert mode**\
   Switch to **Expert mode** in the **Config Editor**. Only there you see the field for the version.

4. **Enter version**\
   In the **Server** section, enter the desired version in the **Server version** field.

   > [!TIP]
   > **Example**
   >
   > ```text
   > v3.9.3
   > ```

   All available versions can be found on [GitHub](https://github.com/BeamMP/BeamMP-Server/releases). Versions from `v3.1.2` on are supported. Enter `latest` (default) to always use the newest version.

5. **Check automatic updates**\
   The **Automatic updates** switch in the **Server** section must be turned on (default). Only then the server switches to the entered version on start. With `latest` the server then gets the newest version on start, a fixed number stays on exactly that version.

6. **Restart the server**\
   Save the setting and restart your server.

> [!NOTE]
> If the server cannot find the entered version on start, it keeps starting with the installed version. In that case, check how you spelled the version.
