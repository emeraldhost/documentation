---
slug: "welt-seed-aendern"
language: "de"
title: "So änderst Du den Welt Seed Deines FOUNDRY Servers"
description: "Welt Seed auf einem FOUNDRY Server ändern"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["foundry"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Welt Seed ändern"
sort: 10
related: ["gameserver/foundry/change-server-name", "gameserver/foundry/change-world-name", "gameserver/foundry/create-backup", "gameserver/foundry/enable-server-list"]
---

Der Seed bestimmt, wie eine neu generierte Welt aussieht. Gleicher Seed ergibt die gleiche Karte. Du kannst den Wert im **Config-Editor** Deines Servers anpassen.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Seed ändern**\
   Trage in der Gruppe **Welt** im Feld **Seed** den gewünschten Wert ein und speichere die Einstellung. Erlaubt sind nur Ziffern, Standard ist `42938743982`.

4. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderung übernommen wird.

> [!WARNING]
> Das Ändern des Seeds wirkt sich nur auf neu generierte Welten aus. Bestehende Welten behalten ihren ursprünglichen Seed. Für eine neue Welt mit dem neuen Seed änderst Du zusätzlich den [Weltnamen](/tutorials/gameserver/foundry/change-world-name).
