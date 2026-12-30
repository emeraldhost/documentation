---
slug: "seed-aendern"
language: "de"
title: "So änderst Du den Seed Deines Rust Servers"
description: "Server Seed auf einem Rust Server ändern"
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
short_title: "Seed ändern"
sort: 6
related: ["gameserver/rust/change-map", "gameserver/rust/change-max-players", "gameserver/rust/change-server-description", "gameserver/rust/change-server-name"]
---

Mit dem Seed bestimmst Du, welche Welt auf Deinem Server generiert wird.

> [!NOTE]
> Der Seed ist eine Zahl mit bis zu 10 Ziffern. Gleicher Seed und gleiche **Größe der Welt** ergeben dieselbe Karte. Mit `0` behält Dein Server den bisherigen Seed. Hast Du eine **Eigene Karte (URL)** eingetragen, wird der Seed nicht verwendet.

> [!WARNING]
> Das Ändern des Seeds auf einem bestehenden Savegame hat keinen Effekt, die Änderung greift erst, wenn eine neue Map generiert wird. Dafür wipst Du Deinen Server auf der Seite **Welten**, siehe [Server wipen](/tutorials/gameserver/rust/wipe-server). Der Wipe löscht Karte und Spielerdaten.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Seed anpassen**\
   Trage im Bereich **Welt und Karte** den gewünschten Wert im Feld **Seed** ein und speichere die Einstellung.

4. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderung übernommen wird.
