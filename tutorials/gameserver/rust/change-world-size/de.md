---
slug: "weltgroesse-aendern"
language: "de"
title: "So änderst Du die Weltgröße Deines Rust Servers"
description: "Weltgröße auf einem Rust Server ändern"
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
short_title: "Weltgröße ändern"
sort: 14
related: ["gameserver/rust/change-server-description", "gameserver/rust/change-server-name", "gameserver/rust/create-backup", "gameserver/rust/install-umod"]
---

Die Weltgröße bestimmt, wie groß die generierte Welt auf Deinem Server ist.

> [!NOTE]
> Erlaubt sind Werte von 1000 (klein) bis 6000 (groß), Standard: 3000. Größere Maps benötigen mehr RAM und längere Ladezeiten. Hast Du eine **Eigene Karte (URL)** eingetragen, wird die Weltgröße nicht verwendet.

> [!WARNING]
> Rust lädt nach dem nächsten Neustart eine andere Karte, auf der die bisherigen Bauten und Kisten fehlen. Ändere den Wert deshalb nur zusammen mit einem Wipe und erstelle vorher ein Backup, siehe [Server wipen](/tutorials/gameserver/rust/wipe-server).

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Weltgröße anpassen**\
   Trage im Bereich **Welt und Karte** den gewünschten Wert im Feld **Größe der Welt** ein und speichere die Einstellung.

4. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderung übernommen wird.
