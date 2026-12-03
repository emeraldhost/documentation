---
slug: "spieler-schaden-deaktivieren"
language: "de"
title: "So deaktivierst Du Spieler-Schaden auf Deinem American Truck Simulator Server"
description: "Schritt-für-Schritt-Anleitung, wie Du in American Truck Simulator den Spieler-Schaden deaktivieren kannst."
tags: []
date: "2025-09-09"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["american-truck-simulator"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spieler-Schaden deaktivieren"
sort: 6
related: ["gameserver/american-truck-simulator/add-mods", "gameserver/american-truck-simulator/create-backup", "gameserver/american-truck-simulator/join-server", "gameserver/american-truck-simulator/kick-ban-players"]
---

Ob Fahrzeuge bei Zusammenstößen zwischen Spielern Schaden nehmen, stellst Du in der Verwaltung Deines Servers im **Config-Editor** ein.

1. **Server stoppen**\
   Öffne die Verwaltung Deines American Truck Simulator Servers und stoppe den Server. Die Servereinstellungen lassen sich nur speichern, während der Server gestoppt ist.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Schalter ausschalten**\
   Schalte im Bereich **Verkehr und Gameplay** den Schalter **Schaden bei Kollisionen** aus.

4. **Speichern und starten**\
   Speichere die Einstellung und starte Deinen Server.

> [!NOTE]
> Der Schalter steuert den Eintrag `player_damage` in der Datei `server_config.sii` im Ordner `.local/share/American Truck Simulator`. Nach der Installation ist er eingeschaltet (`player_damage: true`).
