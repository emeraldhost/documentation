---
slug: "content-bundle-aendern"
language: "de"
title: "So änderst Du das Content Bundle auf Deinem Core Keeper Server"
description: "Content Bundle auf einem Core Keeper Server ändern"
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
short_title: "Content Bundle ändern"
sort: 3
related: ["gameserver/core-keeper/add-savegame", "gameserver/core-keeper/ban-players", "gameserver/core-keeper/change-game-id", "gameserver/core-keeper/change-server-name"]
---

Mit Content Bundles kannst Du zusätzliche Inhalte auf Deinem Server aktivieren.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor** und wechsle in den **Expertenmodus**. Erst dort siehst Du das Feld **Inhaltspakete**.

3. **Inhaltspakete eintragen**\
   Trage im Feld **Inhaltspakete** im Bereich **Welt** den gewünschten Bundle-Namen ein. Für mehrere Bundles trenne die Namen mit Leerzeichen. Erlaubt sind nur Buchstaben, Zahlen und Leerzeichen.

   > [!TIP]
   > **Beispiel**
   >
   > ```text
   > GiantCicadaBossDungeon NatureBiomeCicadas GuaranteedOases
   > ```

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!NOTE]
> Die Inhaltspakete gelten nur für neue Welten. Eine bestehende Welt bekommt die Inhalte nicht nachträglich. Möchtest Du die Pakete nutzen, starte eine neue Welt über eine neue [Weltnummer](/tutorials/gameserver/core-keeper/change-world-index). Bleibt das Feld leer, aktiviert der Server keine zusätzlichen Inhalte.
