---
slug: "server-name-aendern"
language: "de"
title: "So änderst Du den Server Namen Deines Stormforge Servers"
description: "Ändere den Namen Deines Stormforge Servers über das Feld Servername im Config-Editor."
tags: []
date: "2026-11-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["stormforge"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server Name ändern"
sort: 7
related: ["gameserver/stormforge/set-server-password", "gameserver/stormforge/change-max-players", "gameserver/stormforge/join-server"]
---

Den Namen Deines Servers legst Du im **Config-Editor** fest. Auf einem neuen Server lautet er `Stormforge Server by emeraldhost.de`.

1. **Verwaltung öffnen**\
   Öffne die **Verwaltung** Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Servername ändern**\
   Trage im Bereich **Allgemein** den gewünschten Namen im Feld **Servername** ein und speichere die Einstellung. Der Name darf höchstens 64 Zeichen lang sein, und das Feld darf nicht leer bleiben.

4. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderung übernommen wird.

> [!NOTE]
> Ändere den Namen immer im **Config-Editor**. Bei jedem Start wird der Wert aus dem Feld **Servername** als `serverName` in die Datei `settings.json` geschrieben. Eine Änderung von Hand in der Datei wird dabei überschrieben.
