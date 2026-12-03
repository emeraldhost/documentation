---
slug: "crossplay-aktivieren"
language: "de"
title: "So nutzt Du Crossplay auf Deinem Arma Reforger Server"
description: "Crossplay auf einem Arma Reforger Server nutzen, damit Spieler auf PC, Xbox und PlayStation 5 gemeinsam spielen"
tags: []
date: "2026-10-02"
visibility: "public"
cta: "gameserver"
product_keys: ["arma-reforger"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Crossplay nutzen"
sort: 14
related: ["gameserver/arma-reforger/join-server", "gameserver/arma-reforger/configure-server", "gameserver/arma-reforger/add-mods", "gameserver/arma-reforger/troubleshoot-server"]
---
Mit Crossplay können Spieler auf PC, Xbox und PlayStation 5 gemeinsam auf Deinem Server spielen. Nach der Installation ist Crossplay auf Deinem Server eingeschaltet. Du schaltest es im **Config-Editor** über den Schalter **Crossplay** ein oder aus.

## Crossplay ein- oder ausschalten

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Crossplay einstellen**\
   Schalte den Schalter **Crossplay** ein, damit auch Spieler auf Xbox und PlayStation 5 beitreten können. Ausgeschaltet können nur PC-Spieler beitreten.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

| Plattform | Crossplay eingeschaltet | Crossplay ausgeschaltet |
|-----------|-------------------------|-------------------------|
| PC | Ja | Ja |
| Xbox | Ja | Nein |
| PlayStation 5 | Ja | Nein |

> [!NOTE]
> Der Schalter **Crossplay** schreibt den Eintrag `crossPlatform` im Bereich `game` der `config.json`. Die Verwaltung überschreibt diesen Eintrag beim Serverstart nicht, Deine Einstellung bleibt also erhalten. Welche Einträge die Verwaltung bei jedem Start überschreibt, erfährst Du unter [Server konfigurieren](/tutorials/gameserver/arma-reforger/configure-server).

## Darauf solltest Du für Konsolenspieler achten

Wenn Spieler auf Xbox und PlayStation 5 auf Deinem Server mitspielen sollen, beachte diese zwei Punkte.

### Mods für Konsolen

Nicht jeder Mod ist auch für Xbox und PlayStation 5 verfügbar. Ist ein Mod aus dem Bereich `"mods"` der `config.json` auf einer Konsole nicht verfügbar, können Spieler dieser Konsole Deinem Server unter Umständen nicht beitreten. Lass deshalb nach dem Hinzufügen neuer Mods einen Konsolenspieler den Beitritt testen.

Wie Du Mods einträgst, erfährst Du in der Anleitung [Mods hinzufügen](/tutorials/gameserver/arma-reforger/add-mods).

### BattlEye eingeschaltet lassen

Lass für Konsolenspieler BattlEye eingeschaltet. Ohne BattlEye wird Dein Server PlayStation-5-Spielern im Server-Browser nicht angezeigt. So prüfst Du die Einstellung:

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **BattlEye prüfen**\
   Stelle sicher, dass der Schalter **BattlEye** eingeschaltet ist.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

## So treten Konsolenspieler Deinem Server bei

Konsolenspieler finden Deinen Server über die Suche im Server-Browser. Dafür muss Dein Server dort sichtbar sein.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Sichtbarkeit prüfen**\
   Stelle sicher, dass der Schalter **In der Serverliste** eingeschaltet ist.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

5. **Server suchen**\
   Die Spieler öffnen in Arma Reforger den **Multiplayer**-Bereich und suchen dort nach dem Namen Deines Servers.

> [!NOTE]
> Eine ausführliche Anleitung zum Beitreten findest Du unter [Server beitreten](/tutorials/gameserver/arma-reforger/join-server).
