---
slug: "mods-hinzufuegen"
language: "de"
title: "So fügst Du Mods zu Deinem Project Zomboid Server hinzu"
description: "Mods auf einem Project Zomboid Server hinzufügen"
tags: []
date: "2025-11-03"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["project-zomboid"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Mods hinzufügen"
sort: 4
related: ["gameserver/project-zomboid/add-admin", "gameserver/project-zomboid/add-savegame", "gameserver/project-zomboid/change-max-players", "gameserver/project-zomboid/change-server-description"]
---

Du kannst Steam Workshop Mods auf Deinem Server installieren, um das Spielerlebnis zu erweitern.

## Workshop-ID und Mod-ID herausfinden

1. **Steam Workshop öffnen**\
   Öffne den [Steam Workshop für Project Zomboid](https://steamcommunity.com/app/108600/workshop/) und suche den gewünschten Mod.

2. **Workshop-ID kopieren**\
   Die Workshop-ID findest Du in der URL der Workshop-Seite. Kopiere die Zahl nach `?id=`.

   > [!TIP]
   > **Beispiel**\
   > In der URL `https://steamcommunity.com/sharedfiles/filedetails/?id=2392709985` ist die Workshop-ID `2392709985`.

3. **Mod-ID finden**\
   Die Mod-ID findest Du auf der Workshop-Seite in der Beschreibung des Mods (oft als „Mod ID“ angegeben).

## Mods zum Server hinzufügen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor** und öffne den Bereich **Mods und Karten**.

3. **Workshop-IDs eintragen**\
   Trage im Feld **Workshop-IDs** jede Workshop-ID als eigenen Eintrag ein.

4. **Mod-IDs eintragen**\
   Trage im Feld **Mod-IDs** die passenden Mod-IDs ein, ebenfalls jede als eigenen Eintrag.

   > [!TIP]
   > **Beispiel**\
   > Workshop-IDs: `2392709985` und `2392987599`\
   > Mod-IDs: `jiggasGreenfireMelee` und `tsarslib`

5. **Speichern und neu starten**\
   Klicke auf **Prüfen und speichern** und wähle **Neu starten**. Die Mods werden beim Start automatisch heruntergeladen.

> [!NOTE]
> Die beiden Felder schreiben die Einträge `WorkshopItems=` und `Mods=` in die Datei `/.cache/Server/ProjectZomboid.ini`. Project Zomboid schreibt diese Datei beim Beenden selbst zurück. Deshalb stoppt der **Config-Editor** den Server vor dem Speichern.

> [!TIP]
> Bringt ein Mod eine eigene Karte mit, trage ihren Namen im Feld **Karten** im selben Bereich ein, und zwar vor `Muldraugh, KY`. Sonst wird die Karte nicht geladen.

> [!IMPORTANT]
> Alle Spieler müssen die **gleichen Mods** über den Steam Workshop abonniert haben, um dem Server beitreten zu können.
