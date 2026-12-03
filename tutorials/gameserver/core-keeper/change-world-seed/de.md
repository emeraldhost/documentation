---
slug: "welt-seed-aendern"
language: "de"
title: "So änderst Du den Welt Seed auf Deinem Core Keeper Server"
description: "Welt Seed auf einem Core Keeper Server ändern"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["core-keeper"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Welt Seed ändern"
sort: 15
related: ["gameserver/core-keeper/change-world-index", "gameserver/core-keeper/change-world-mode", "gameserver/core-keeper/create-backup", "gameserver/core-keeper/download-savegame"]
---

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Welt Seed eintragen**\
   Trage den gewünschten Seed (`0` bis `2147483647`) im Feld **Seed** im Bereich **Welt** ein. Mit `0` wählt der Server einen zufälligen Seed.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!NOTE]
> Der Seed wird nur bei der Erstellung einer neuen Welt verwendet. Bei einer bestehenden Welt hat eine Änderung keine Auswirkung. Für eine neue Welt trägst Du eine neue [Weltnummer](/tutorials/gameserver/core-keeper/change-world-index) ein.
