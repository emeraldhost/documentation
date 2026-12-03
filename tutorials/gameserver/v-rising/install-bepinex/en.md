---
slug: "install-bepinex"
language: "en"
title: "How to Install BepInEx on Your V Rising Server"
description: "Install BepInEx on a V Rising server"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["v-rising"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Install BepInEx"
sort: 4
related: ["gameserver/v-rising/add-mods", "gameserver/v-rising/download-savegame", "gameserver/v-rising/add-savegame", "gameserver/v-rising/change-game-settings"]
---

**BepInEx** is the mod framework V Rising mods are built on. It is loaded through the files `winhttp.dll` and `doorstop_config.ini` and the `BepInEx` folder in the root directory of the server.

> [!IMPORTANT]
> Your V Rising server starts without BepInEx. If you upload the [BepInExPack V Rising](https://thunderstore.io/c/v-rising/p/BepInEx/BepInExPack_V_Rising/) to the root directory via SFTP, the files stay on the server, but the server does not load BepInEx on start. You therefore cannot use BepInEx, and with it mods, on your V Rising server at the moment.

If you have already uploaded BepInEx, it does not affect the start of your server. If you want to remove the files anyway, stop your server and delete the `BepInEx` folder and the files `winhttp.dll` and `doorstop_config.ini` from the root directory via [SFTP](/tutorials/gameserver/establish-sftp-connection).

> [!TIP]
> If you have questions about mods on your V Rising server, open a [support ticket](https://emeraldhost.de/en/support).
