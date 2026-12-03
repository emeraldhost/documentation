---
slug: "welt-ohne-spieler-pausieren"
language: "de"
title: "So legst Du fest, ob die Welt Deines Stormforge Servers ohne Spieler pausiert"
description: "Im Config-Editor festlegen, ob die Welt Deines Stormforge Servers ohne Spieler pausiert oder weiterläuft."
tags: []
date: "2026-11-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["stormforge"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Welt ohne Spieler pausieren"
sort: 9
related: ["gameserver/stormforge/change-world-settings", "gameserver/stormforge/change-world-seed", "gameserver/stormforge/control-automatic-updates"]
---

Im Auslieferungszustand pausiert die Welt Deines Stormforge Servers, solange niemand online ist. Der Server selbst läuft dabei weiter. Das steuerst Du in der Verwaltung im **Config-Editor** mit dem Schalter **Pausieren, wenn niemand online ist**.

| Schalter | Wirkung |
| --- | --- |
| Eingeschaltet (Standard) | Die Welt pausiert, solange niemand online ist. |
| Ausgeschaltet | Die Welt läuft weiter, auch wenn niemand online ist. |

## pauseWhenEmpty ändern

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Schalter umstellen**\
   Stelle im Bereich **Allgemein** den Schalter **Pausieren, wenn niemand online ist** ein oder aus.

4. **Speichern und neu starten**\
   Klicke auf **Prüfen und speichern** und wähle **Neu starten**.

> [!NOTE]
> Der Schalter schreibt den Schlüssel `pauseWhenEmpty` auf der obersten Ebene der Datei `settings.json` im Hauptverzeichnis Deines Servers. Bearbeitest Du die Datei stattdessen von Hand, tu das nur bei gestopptem Server, denn der laufende Server schreibt sie selbst neu. Die Datei muss gültiges JSON bleiben. Was bei einer fehlerhaften `settings.json` passiert, liest Du unter [Welt-Einstellungen ändern](/tutorials/gameserver/stormforge/change-world-settings).
