---
slug: "gsl-token-setzen"
language: "de"
title: "So setzt Du den GSL Token auf Deinem Insurgency: Sandstorm Server"
description: "GSL Token auf einem Insurgency: Sandstorm Server setzen"
tags: []
date: "2026-06-23"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["insurgency-sandstorm"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "GSL Token setzen"
sort: 8
related: ["gameserver/insurgency-sandstorm/kick-ban-players", "gameserver/insurgency-sandstorm/set-game-stats-token", "gameserver/insurgency-sandstorm/set-map-cycle", "gameserver/insurgency-sandstorm/set-server-password"]
---

Der GSL Token (Game Server Login Token) wird benötigt, damit Dein Server in der Serverliste angezeigt wird.

## Token generieren

1. **Steam Game Server Seite öffnen**\
   Öffne [https://steamcommunity.com/dev/managegameservers](https://steamcommunity.com/dev/managegameservers) und melde Dich mit Deinem Steam-Konto an.

2. **Token erstellen**\
   Erstelle einen neuen Token mit der App-ID **581320** (Insurgency: Sandstorm) und kopiere ihn.

## Token hinterlegen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Token eintragen**\
   Füge den Token in der Gruppe **Server und Mods** im Feld **Steam-Gameserver-Token** ein und speichere die Einstellung.

4. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderung übernommen wird.

> [!NOTE]
> Zusätzlich wird ein [Game Stats Token](/tutorials/gameserver/insurgency-sandstorm/set-game-stats-token) benötigt, damit Dein Server in der Serverliste erscheint.
