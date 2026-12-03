---
slug: "savegame-name-aendern"
language: "de"
title: "So änderst Du den Savegame-Namen Deines Empyrion Servers"
description: "Savegame-Namen auf einem Empyrion Server ändern"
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
short_title: "Savegame-Name ändern"
sort: 5
related: ["gameserver/empyrion-galactic-survival/change-gamemode", "gameserver/empyrion-galactic-survival/change-max-players", "gameserver/empyrion-galactic-survival/change-seed", "gameserver/empyrion-galactic-survival/change-server-description"]
---

Du kannst festlegen, welcher Spielstand von Deinem Server geladen wird.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Savegame-Namen ändern**\
   Trage im Bereich **Spielstand** den gewünschten Namen im Feld **Name des Spielstands** ein und speichere die Einstellung. Erlaubt sind bis zu 20 Buchstaben, Ziffern, `_` und `-`, der Standard ist `NewGame_0`.

4. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderung übernommen wird.

> [!NOTE]
> Dieser Wert bestimmt, welcher Savegame-Ordner unter `/Saves/Games/` geladen wird. Durch Ändern wird ein anderer Spielstand geladen oder ein neuer erstellt, der alte bleibt erhalten. Für einen neuen Spielstand gelten die Felder **Spielmodus**, **Szenario** und **Seed** im selben Bereich.

> [!TIP]
> Deine Spielstände findest Du in der Verwaltung auch unter **Welten**. Dort wechselst Du den Spielstand, legst neue an, benennst sie um oder lädst sie hoch und herunter.
