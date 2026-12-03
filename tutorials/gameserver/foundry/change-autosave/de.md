---
slug: "autosave-aendern"
language: "de"
title: "So änderst Du das Autosave-Intervall auf Deinem FOUNDRY Server"
description: "Autosave-Intervall auf einem FOUNDRY Server ändern"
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
short_title: "Autosave ändern"
sort: 1
related: ["gameserver/foundry/change-max-players", "gameserver/foundry/change-server-name", "gameserver/foundry/change-world-name", "gameserver/foundry/change-world-seed"]
---

FOUNDRY speichert den Spielstand in regelmäßigen Abständen automatisch. Das Intervall lässt sich direkt über die Verwaltung anpassen.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Intervall festlegen**\
   Trage in der Gruppe **Server** im Feld **Automatisch speichern alle** den gewünschten Wert in Sekunden ein (z.B. `300` für 5 Minuten). Erlaubt sind Werte von `60` bis `86400`, Standard ist `300`.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!TIP]
> Ein kurzes Intervall sichert öfter, kann aber bei größeren Fabriken zu kurzen Lags führen. Ein zu langes Intervall erhöht dagegen das Risiko, Fortschritt zu verlieren. `300` (5 Minuten) ist ein guter Kompromiss.
