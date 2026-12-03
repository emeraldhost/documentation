---
slug: "bepinex-installieren"
language: "de"
title: "So installierst Du BepInEx auf Deinem V Rising Server"
description: "BepInEx auf einem V Rising Server installieren"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["v-rising"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "BepInEx installieren"
sort: 3
related: ["gameserver/v-rising/add-mods", "gameserver/v-rising/download-savegame", "gameserver/v-rising/add-savegame", "gameserver/v-rising/change-game-settings"]
---

**BepInEx** ist das Mod-Framework, auf dem Mods für V Rising aufbauen. Es wird über die Dateien `winhttp.dll` und `doorstop_config.ini` sowie den Ordner `BepInEx` im Hauptverzeichnis des Servers geladen.

> [!IMPORTANT]
> Dein V Rising Server startet ohne BepInEx. Lädst Du das [BepInExPack V Rising](https://thunderstore.io/c/v-rising/p/BepInEx/BepInExPack_V_Rising/) per SFTP in das Hauptverzeichnis hoch, bleiben die Dateien zwar liegen, der Server lädt BepInEx beim Start aber nicht. BepInEx und damit auch Mods kannst Du auf Deinem V Rising Server deshalb derzeit nicht nutzen.

Hast Du BepInEx bereits hochgeladen, stört das den Start Deines Servers nicht. Möchtest Du die Dateien trotzdem entfernen, stoppe Deinen Server und lösche per [SFTP](/tutorials/gameserver/establish-sftp-connection) den Ordner `BepInEx` sowie die Dateien `winhttp.dll` und `doorstop_config.ini` aus dem Hauptverzeichnis.

> [!TIP]
> Hast Du Fragen zu Mods auf Deinem V Rising Server, erstelle ein [Support-Ticket](https://emeraldhost.de/de/support).
