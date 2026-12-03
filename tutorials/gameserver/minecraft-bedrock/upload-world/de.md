---
slug: "welt-hochladen"
language: "de"
title: "So lädst Du eine Welt auf Deinen Minecraft Bedrock Server hoch"
description: "Schritt-für-Schritt-Anleitung, wie Du in Minecraft Bedrock Edition Deine eigene Welt hochlädst und den Server korrekt konfigurierst."
tags: []
date: "2025-08-26"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["minecraft-bedrock"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Welt Hochladen"
sort: 15
related: ["gameserver/minecraft-bedrock/increase-slots", "gameserver/minecraft-bedrock/join-server", "gameserver/minecraft-bedrock/kick-ban-players", "gameserver/minecraft-bedrock/use-tp-command"]
---

> [!CAUTION]
> Lädst Du die Welt wie unten beschrieben per Datei-Browser oder SFTP hoch, dürfen die Welt-Dateien kein Archiv wie z. B. `.zip` oder `.mcworld` sein. Entpacke die Welt vorher. Achte darauf, dass der Ordnername unverändert bleibt.

> [!TIP]
> Eine Welt als `.mcworld`- oder `.zip`-Datei lädst Du in der Verwaltung auf der Seite **Welten** über **Hochladen** hoch. Dort wird sie automatisch entpackt.

1. **Server stoppen**\
   Stoppe Deinen Minecraft Bedrock Edition Server.

2. **Datei-Browser öffnen**\
   Öffne Dein Dashboard, wähle Deinen Server aus und gehe zum Datei-Browser **oder** verbinde Dich per SFTP mit Deinem Server. Eine Anleitung hierzu findest Du hier: [SFTP-Verbindung herstellen](/tutorials/gameserver/establish-sftp-connection).

3. **Welt hochladen**\
   Lade Deine neue Welt in den Ordner `worlds` hoch.

4. **Config-Editor öffnen**\
   Navigiere in der Verwaltung zum **Config-Editor**.

5. **Weltname ändern**\
   Trage in der Gruppe **Welt** im Feld **Weltname** den Ordnernamen Deiner hochgeladenen Welt ein (z. B. `Neue Welt`). Der Config-Editor schreibt ihn als `level-name` in die Datei `server.properties`.

6. **Speichern und starten**\
   Klicke auf **Prüfen und speichern** und starte Deinen Server.
