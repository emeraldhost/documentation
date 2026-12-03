---
slug: "ki-deaktivieren"
language: "de"
title: "So deaktivierst oder begrenzt Du die KI auf Deinem Arma Reforger Server"
description: "KI auf einem Arma Reforger Server komplett deaktivieren oder die Anzahl der KI-Einheiten begrenzen"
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
short_title: "KI deaktivieren"
sort: 19
related: ["gameserver/arma-reforger/improve-performance", "gameserver/arma-reforger/configure-server", "gameserver/arma-reforger/change-scenario-settings", "gameserver/arma-reforger/set-up-game-master"]
---
In der Verwaltung kannst Du im **Config-Editor** die KI auf Deinem Server komplett abschalten oder eine Obergrenze für die Anzahl der KI-Einheiten festlegen. Das ist z.B. sinnvoll für reine PvP-Server oder um die Serverleistung zu schonen.

> [!NOTE]
> Die Felder **KI aus** und **KI-Limit** schreiben die Einträge `disableAI` und `aiLimit` im Bereich `"operating"` der `config.json`. Dieser Bereich steht nach der Installation bereits in der Datei. Die Verwaltung überschreibt ihn beim Serverstart nicht, Deine Einstellungen bleiben also erhalten.

## Verfügbare Optionen

| Feld im Config-Editor | Eintrag in der config.json | Nach der Installation | Beschreibung |
|-----------------------|----------------------------|-----------------------|--------------|
| **KI aus** | `disableAI` | ausgeschaltet (`false`) | Eingeschaltet wird die KI auf dem Server komplett deaktiviert. |
| **KI-Limit** | `aiLimit` | `-1` | Maximale Anzahl an KI-Einheiten (`-1` bis `10000`). Ist die Grenze erreicht, kann kein System weitere KI spawnen. `-1` bedeutet keine Grenze. |

Beide Felder findest Du im **Config-Editor** im Bereich **Betrieb und Leistung**.

## KI komplett deaktivieren

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **KI ausschalten**\
   Schalte im Bereich **Betrieb und Leistung** den Schalter **KI aus** ein.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!WARNING]
> Mit dem Schalter **KI aus** wird die KI-Funktionalität auf dem Server vollständig abgeschaltet. Szenarien, in denen KI-Gegner oder KI-Trupps vorkommen (z.B. Combat Ops oder Conflict mit KI-Trupps), funktionieren dann nicht mehr wie vorgesehen. Wähle die vollständige Deaktivierung nur, wenn Dein Szenario ohne KI auskommt.

## Anzahl der KI-Einheiten begrenzen

Statt die KI komplett abzuschalten, kannst Du auch eine Obergrenze festlegen. Das hilft vor allem bei Leistungsproblemen durch zu viele KI-Einheiten. Die Grenze gilt für alle Systeme, die KI spawnen – damit z.B. auch für KI, die ein [Game Master](/tutorials/gameserver/arma-reforger/set-up-game-master) platziert.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **KI-Limit eintragen**\
   Trage im Bereich **Betrieb und Leistung** im Feld **KI-Limit** die gewünschte Höchstzahl ein, z.B. `60`.

   Ist der Schalter **KI aus** eingeschaltet, schalte ihn aus – sonst bleibt die KI komplett deaktiviert und die Grenze hat keine Wirkung.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!NOTE]
> Um die Begrenzung wieder aufzuheben, trägst Du im Feld **KI-Limit** wieder `-1` ein. Spielerlimits pro Fraktion legst Du über den Bereich `missionHeader` fest – siehe [Szenario-Einstellungen ändern](/tutorials/gameserver/arma-reforger/change-scenario-settings).

> [!TIP]
> Weitere Tipps für eine bessere Serverleistung findest Du in der Anleitung [Performance verbessern](/tutorials/gameserver/arma-reforger/improve-performance). Einen Überblick über alle Einstellungen bekommst Du unter [Server konfigurieren](/tutorials/gameserver/arma-reforger/configure-server).
