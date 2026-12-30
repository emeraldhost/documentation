---
slug: "map-aendern"
language: "de"
title: "So änderst Du die Map Deines Rust Servers"
description: "Map auf einem Rust Server ändern"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-30"
cta: "gameserver"
product_keys: ["rust"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Map ändern"
sort: 4
related: ["gameserver/rust/change-autosave-interval", "gameserver/rust/change-max-players", "gameserver/rust/change-seed", "gameserver/rust/change-server-description"]
---

Mit der Map legst Du fest, welche Welt Rust auf Deinem Server verwenden soll.

> [!NOTE]
> Im Feld **Karte** wählst Du zwischen **Zufallskarte**, **Barren**, **Hapis Island**, **Savas Island** und **Craggy Island**. Die **Zufallskarte** erzeugt eine Karte aus **Größe der Welt** und **Seed**, die übrigen sind feste Karten. Standard: **Zufallskarte**.

> [!WARNING]
> Rust lädt nach dem nächsten Neustart eine andere Karte, auf der die bisherigen Bauten und Kisten fehlen. Ändere den Wert deshalb nur zusammen mit einem Wipe und erstelle vorher ein Backup, siehe [Server wipen](/tutorials/gameserver/rust/wipe-server).

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Map anpassen**\
   Wähle im Bereich **Welt und Karte** die gewünschte Map im Feld **Karte** aus und speichere die Einstellung.

4. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderung übernommen wird.

> [!TIP]
> Eine eigene Map lädst Du über das Feld **Eigene Karte (URL)**, siehe [Custom Map URL setzen](/tutorials/gameserver/rust/set-custom-map-url).
