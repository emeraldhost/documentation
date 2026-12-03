---
slug: "welt-index-aendern"
language: "de"
title: "So änderst Du den Welt Index auf Deinem Core Keeper Server"
description: "Welt Index auf einem Core Keeper Server ändern"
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
short_title: "Welt Index ändern"
sort: 13
related: ["gameserver/core-keeper/change-game-id", "gameserver/core-keeper/change-server-name", "gameserver/core-keeper/change-world-mode", "gameserver/core-keeper/change-world-seed"]
---

Der Welt Index bestimmt, welche Welt geladen wird. Er muss mit der Zahl Deiner Welt-Datei übereinstimmen (z.B. `0` für `0.world.gzip`).

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Welt Index eintragen**\
   Trage die gewünschte Zahl (`0` bis `99`) im Feld **Weltnummer** im Bereich **Welt** ein.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!TIP]
> **Beispiel**\
> Wenn Deine Welt-Datei `3.world.gzip` heißt, muss die Weltnummer `3` sein.

> [!NOTE]
> Gibt es zu einer Nummer noch keine Welt, startet der Server eine neue Welt. Die bisherige Welt bleibt erhalten und lässt sich später über ihre Nummer wieder laden.
