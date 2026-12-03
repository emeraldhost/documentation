---
slug: "seed-aendern"
language: "de"
title: "So änderst Du den Seed Deines Empyrion Servers"
description: "Seed auf einem Empyrion Server ändern"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["empyrion-galactic-survival"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Seed ändern"
sort: 6
related: ["gameserver/empyrion-galactic-survival/change-max-players", "gameserver/empyrion-galactic-survival/change-savegame-name", "gameserver/empyrion-galactic-survival/change-server-description", "gameserver/empyrion-galactic-survival/change-server-name"]
---

Du kannst den Seed anpassen, der zur Generierung der Welt verwendet wird.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Seed ändern**\
   Trage im Bereich **Spielstand** im Feld **Seed** eine Zahl von `1` bis `9999999` ein und speichere die Einstellung. Der Standard ist `1011345`.

4. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderung übernommen wird.

> [!WARNING]
> Das Ändern des Seeds bei einem bereits bestehenden Spielstand generiert die Welt nicht neu. Damit ein neuer Seed verwendet wird, musst Du einen neuen Spielstand anlegen, zum Beispiel mit einem neuen Namen im Feld **Name des Spielstands**, siehe [Savegame-Namen ändern](/tutorials/gameserver/empyrion-galactic-survival/change-savegame-name).
