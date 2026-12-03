---
slug: "map-aendern"
language: "de"
title: "So änderst Du die Map auf Deinem Soulmask Server"
description: "Map auf einem Soulmask Server ändern"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["soulmask"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Map ändern"
sort: 5
related: ["gameserver/soulmask/add-mods", "gameserver/soulmask/add-savegame", "gameserver/soulmask/change-max-players", "gameserver/soulmask/change-server-name"]
---

Du kannst zwischen den verfügbaren Maps wechseln.

> [!WARNING]
> Für die Shifting Sands Map benötigst Du das **Shifting Sands DLC**. Alle Spieler müssen das DLC ebenfalls besitzen. Beim Map-Wechsel werden Spieler aufgefordert, einen neuen Charakter zu erstellen.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Map auswählen**\
   Wähle im Bereich **Welt und Speichern** im Feld **Karte** die gewünschte Map aus:

   | Auswahl | Ordner der Welt auf dem Server |
   |---------|--------------------------------|
   | **Cloud Mist Forest** (Standard) | `Level01_Main` |
   | **Shifting Sands** (DLC) | `DLC_Level01_Main` |

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!NOTE]
> Jede Map hat ihre eigene Welt. Wechselst Du zum ersten Mal auf eine Map, startet der Server dort eine neue Welt. Die Welt der anderen Map bleibt in ihrem Ordner erhalten und wird wieder geladen, sobald Du zurückwechselst.

> [!TIP]
> Einen Cross-Map-Verbund aus zwei Servern, in dem Spieler zwischen beiden Maps reisen, kannst Du derzeit nicht selbst in der Verwaltung einrichten. Mehr dazu unter [Shifting Sands einrichten](/tutorials/gameserver/soulmask/setup-shifting-sands).
