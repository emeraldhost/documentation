---
slug: "enable-bepinex"
language: "en"
title: "How to Enable BepInEx on Your V Rising Server"
description: "Turn on BepInEx in the Config Editor and use mods on a V Rising server"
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
short_title: "Enable BepInEx"
redirect_from: ["gameserver/v-rising/install-bepinex"]
sort: 4
related: ["gameserver/v-rising/add-mods", "gameserver/v-rising/download-savegame", "gameserver/v-rising/add-savegame", "gameserver/v-rising/change-game-settings"]
---

**BepInEx** is the mod framework V Rising mods are built on. Without BepInEx, your server does not load any mods.

On your V Rising server, you turn on BepInEx in the **Config Editor**. You don't need to upload BepInEx for this: while the setting is on, your server installs the [BepInExPack V Rising](https://thunderstore.io/c/v-rising/p/BepInEx/BepInExPack_V_Rising/) itself or updates it to the version we provide on every start and starts with BepInEx. If you uploaded a newer version yourself, it keeps that one. The setting is off by default.

## Turn On BepInEx

1. **Open the Config Editor**\
   Open your V Rising server's dashboard and click **Config Editor** in the left sidebar.

2. **Turn on the setting**\
   Click the **Mods** category on the left under **Settings** and turn on **BepInEx (mod loader)**.

   ![Config Editor, "Mods" card: the "BepInEx (mod loader)" setting with its switch set to "On" is highlighted](images/01-bepinex-einschalten.en.webp)

3. **Review and save**\
   Click **Review and save**. If your server is running, choose **Restart** under **When saving** in the **Save changes** dialog and confirm with **Stop, save and start**. If your server is stopped, start it afterwards.

> [!IMPORTANT]
> The first start with BepInEx takes a few minutes longer. BepInEx prepares its files for V Rising once, and only then does the actual server start.

On start, your server installs BepInEx and creates the folders `BepInEx/plugins` and `BepInEx/config` in the root directory. You then upload your mods as `.dll` files to the `BepInEx/plugins` folder. To learn how, see [Add Mods](/tutorials/gameserver/v-rising/add-mods).

> [!NOTE]
> Your mods in `BepInEx/plugins` and their settings in `BepInEx/config` stay unchanged on every start. The server only updates BepInEx itself; you update your mods yourself.

## Turn Off BepInEx

If you turn **BepInEx (mod loader)** off again, your server starts without mods after the next restart. The BepInEx files stay on the server, and so do your mods and their settings. If you turn BepInEx on again later, your mods are active again.

This also applies if you uploaded BepInEx yourself via SFTP in the past: while the setting is off, your server does not load these files. You don't need to remove them.

> [!TIP]
> Back up your save before turning BepInEx on or off (see [Download Savegame](/tutorials/gameserver/v-rising/download-savegame)). A save you played with mods may behave differently without them.

## Check Whether BepInEx Is Loaded

1. **Open the console**\
   Open the console in your server's dashboard and start the server.

2. **Check the startup messages**\
   During startup, messages from BepInEx appear in the console. Once all mods are loaded, BepInEx reports:

   ```text
   Chainloader startup complete
   ```

   If BepInEx is loaded, it also creates the log file `BepInEx/LogOutput.log`.

> [!NOTE]
> If the file `BepInEx/LogOutput.log` is missing after a restart, BepInEx was not loaded. In that case, check in the **Config Editor** whether **BepInEx (mod loader)** is turned on.

## Servers with the Former V Rising BepInEx Product

If you still have a server with the former **V Rising BepInEx** product, it keeps running and always starts with BepInEx. You don't need to change anything there, and you upload your mods to the `BepInEx/plugins` folder as described above.
