---
slug: "spieler-schaden-deaktivieren"
language: "de"
title: "So deaktivierst Du Spieler-Schaden auf Deinem Euro Truck Simulator 2 Server"
description: "Schritt-für-Schritt-Anleitung, wie Du in Euro Truck Simulator 2 den Spieler-Schaden deaktivieren kannst."
tags: []
date: "2025-09-09"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["euro-truck-simulator-2"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spieler-Schaden deaktivieren"
sort: 6
related: ["gameserver/euro-truck-simulator-2/add-mods", "gameserver/euro-truck-simulator-2/create-backup", "gameserver/euro-truck-simulator-2/join-server", "gameserver/euro-truck-simulator-2/kick-ban-players"]
---

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Euro Truck Simulator 2 Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Schaden abschalten**\
   Schalte in der Gruppe **Verkehr und Gameplay** den Schalter **Schaden bei Kollisionen** aus. Unfälle zwischen Spielern bleiben dann folgenlos.

4. **Speichern und neu starten**\
   Klicke auf **Prüfen und speichern** und wähle **Neu starten**.

Der Config-Editor schreibt den Wert als `player_damage: false` in die Datei `server_config.sii`. Da der Server diese Datei beim Stoppen neu schreibt, stoppt der Config-Editor ihn vor dem Speichern immer zuerst.
