---
slug: "add-mods"
language: "en"
title: "How to Add Mods to Your V Rising Server"
description: "Add mods to a V Rising server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-04"
cta: "gameserver"
product_keys: ["v-rising"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Mods"
sort: 2
related: ["gameserver/v-rising/add-admin", "gameserver/v-rising/download-savegame", "gameserver/v-rising/install-bepinex", "gameserver/v-rising/add-savegame"]
---

V Rising mods are based on the mod framework **BepInEx**. For your server to load mods, you turn on BepInEx in the **Config Editor** with the **BepInEx (mod loader)** setting. To learn how, see [Install BepInEx](/tutorials/gameserver/v-rising/install-bepinex). While the setting is off, your server starts without mods.

> [!WARNING]
> Stop your server before adding mods. After a game update, mods may be incompatible and cause crashes.

1. **Turn on BepInEx**\
   Turn on the **BepInEx (mod loader)** setting in the **Mods** category of the **Config Editor** and start your server once. It installs BepInEx and creates the `BepInEx/plugins` folder. This first start takes a few minutes longer. If you have a server with the former **V Rising BepInEx** product, skip this step: it always starts with BepInEx.

   ![Config Editor, "Mods" card: the "BepInEx (mod loader)" setting with its switch set to "On" is highlighted](images/01-bepinex-einschalten.en.webp)

2. **Download mods**\
   Download the desired mods from [Thunderstore](https://thunderstore.io/c/v-rising/) or [Nexus Mods](https://www.nexusmods.com/vrising), for example.

3. **Stop the server**\
   Stop your server via the dashboard.

4. **Upload mod files**\
   Extract the mod and upload the `.dll` file(s) via [SFTP](/tutorials/gameserver/establish-sftp-connection) or the dashboard's **File Manager** to the following directory:

   ```text
   BepInEx/plugins/
   ```

5. **Start the server**\
   Start your server.

> [!IMPORTANT]
> Some mods also need to be installed by the players, others only run on the server. What applies to a mod is usually stated on its page on Thunderstore or Nexus Mods.

> [!NOTE]
> Some mods automatically create configuration files under `BepInEx/config` on first startup. You can adjust these to customize the mods to your liking. Your server does not change your mods or their configuration files on start.
