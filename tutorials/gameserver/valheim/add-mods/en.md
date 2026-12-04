---
slug: "add-mods"
language: "en"
title: "How to Add Mods to Your Valheim Server"
description: "Add mods to a Valheim server"
tags: []
date: "2026-03-10"
visibility: "public"
updated: "2026-12-04"
cta: "gameserver"
product_keys: ["valheim"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Mods"
sort: 4
related: ["gameserver/valheim/download-savegame", "gameserver/valheim/install-bepinex", "gameserver/valheim/add-savegame", "gameserver/valheim/change-branch"]
---

Valheim mods are based on the **BepInEx** framework. For your server to load mods, you turn on BepInEx in the **Config Editor** with the **BepInEx (mod loader)** setting. To learn how, see [Install BepInEx](/tutorials/gameserver/valheim/install-bepinex). While the setting is off, your server starts without mods.

> [!WARNING]
> Stop your server before adding mods. After a game update, mods may be incompatible and cause crashes.

1. **Turn on BepInEx**\
   Turn on the **BepInEx (mod loader)** setting in the **Mods** category of the **Config Editor** and start your server once. It installs BepInEx and creates the `/BepInEx/plugins/` folder. If you have a server with the former **Valheim BepInEx** product, skip this step: it always starts with BepInEx.

   ![Config Editor, "Mods" card: the "BepInEx (mod loader)" setting with its switch set to "On" is highlighted](images/01-bepinex-einschalten.en.webp)

2. **Download mods**\
   Download the desired mods from [Thunderstore](https://thunderstore.io/c/valheim/) or [Nexus Mods](https://www.nexusmods.com/valheim).

3. **Stop the server**\
   Stop your server via the dashboard.

4. **Upload mod files**\
   Extract the mod and upload the `.dll` file(s) via [SFTP](/tutorials/gameserver/establish-sftp-connection) or the dashboard's **File Manager** to the following directory:

   ```text
   /BepInEx/plugins/
   ```

   > [!TIP]
   > **Example**
   >
   > ```text
   > /BepInEx/plugins/
   > ├── ValheimPlus.dll
   > ├── EpicLoot.dll
   > └── BetterArchery.dll
   > ```

5. **Start the server**\
   Start your server.

> [!IMPORTANT]
> Many mods also have to be installed by the players themselves. Whether this applies to a mod is usually stated on its page on Thunderstore or Nexus Mods. Players then install BepInEx and these mods in their local Valheim directory as well.

> [!NOTE]
> Some mods automatically create configuration files under `/BepInEx/config/` on first startup. You can adjust these to customize the mods to your liking. Your server does not change your mods or their configuration files on start.
