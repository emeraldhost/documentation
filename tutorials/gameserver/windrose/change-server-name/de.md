---
slug: "server-name-aendern"
language: "de"
title: "So änderst Du den Server Namen Deines Windrose Servers"
description: "Server Namen auf einem Windrose Server ändern"
tags: []
date: "2026-04-14"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["windrose"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server Name ändern"
sort: 10
related: ["gameserver/windrose/add-savegame", "gameserver/windrose/change-max-players", "gameserver/windrose/change-world-settings", "gameserver/windrose/create-backup"]
---

Du kannst den Anzeigenamen Deines Servers ändern, den Spieler im Spiel sehen.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Servernamen ändern**\
   Trage im Bereich **Allgemein** den gewünschten Namen im Feld **Servername** ein und speichere die Einstellung. Der Name darf höchstens 64 Zeichen lang sein.

4. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderung übernommen wird.

> [!NOTE]
> Die Verwaltung schreibt den Namen bei jedem Start als `ServerName` in die Datei `/R5/ServerDescription.json`. Eine Änderung direkt in der Datei wird deshalb beim nächsten Start überschrieben.
