---
slug: "spielmodus-aendern"
language: "de"
title: "So änderst Du den Spielmodus auf Deinem Counter-Strike 2 Server"
description: "Spielmodus auf einem Counter-Strike 2 Server ändern"
tags: []
date: "2026-04-03"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["counter-strike-2"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spielmodus ändern"
sort: 7
related: ["gameserver/counter-strike-2/add-mods", "gameserver/counter-strike-2/add-workshop-maps", "gameserver/counter-strike-2/change-map", "gameserver/counter-strike-2/configure-server"]
---

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Spielmodus auswählen**\
   Wähle im Bereich **Allgemein** im Feld **Spielmodus** den gewünschten Spielmodus aus.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

## Verfügbare Spielmodi

| Spielmodus im Config-Editor | Wert | Beschreibung |
|-----------------------------|------|-------------|
| **Wettkampf** | `competitive` | Klassisches 5v5 Ranked-Match (Standard) |
| **Wingman** | `wingman` | 2v2 auf kleineren Maps |
| **Gelegenheitsspiel** | `casual` | Lockeres Spiel mit größeren Teams |
| **Deathmatch** | `deathmatch` | Freies Deathmatch ohne Runden |
| **Eigener Modus** | `custom` | Benutzerdefinierter Spielmodus |

> [!NOTE]
> Die Runden-, Team- und Bot-Regeln im **Config-Editor** gelten jeweils für den eingestellten Spielmodus. Wechselst Du den Modus, prüfe diese Felder danach erneut, siehe [Server konfigurieren](/tutorials/gameserver/counter-strike-2/configure-server).

> [!TIP]
> Du kannst die Karte, mit der Dein Server startet, über das Feld **Startkarte** im **Config-Editor** ändern.
