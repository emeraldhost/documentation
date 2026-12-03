---
slug: "spieleinstellungen-aendern"
language: "de"
title: "So änderst Du die Spieleinstellungen auf Deinem V Rising Server"
description: "Voreingestellte Spieleinstellungen auf einem V Rising Server ändern"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["v-rising"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spieleinstellungen ändern"
sort: 14
related: ["gameserver/v-rising/install-bepinex", "gameserver/v-rising/add-savegame", "gameserver/v-rising/change-save-interval", "gameserver/v-rising/change-server-description"]
---

Die Spielregeln Deines V Rising Servers legst Du in der Verwaltung im **Config-Editor** fest. Du hast zwei Möglichkeiten: Du wählst eine fertige Voreinstellung von V Rising oder Du stellst die Spielregeln selbst ein.

## Voreinstellung wählen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Voreinstellung auswählen**\
   Wähle im Bereich **Allgemein** im Feld **Voreinstellung der Spielregeln** die gewünschte Voreinstellung aus:

   | Auswahl | Wert in der Datei |
   |---------|-------------------|
   | **Keine (eigene Spielregeln)** | leer (Standard) |
   | **Standard PvP** | `StandardPVP` |
   | **Standard PvP leicht** | `StandardPvP_Easy` |
   | **Standard PvP schwer** | `StandardPvP_Hard` |
   | **Standard PvE** | `StandardPvE` |
   | **Standard PvE leicht** | `StandardPvE_Easy` |
   | **Standard PvE schwer** | `StandardPvE_Hard` |
   | **Duo PvP** | `DuoPvP` |
   | **Solo PvP** | `SoloPvP` |
   | **Hardcore PvP** | `HardcorePvP` |
   | **Stufe 30 PvP** | `Level30PvP` |
   | **Stufe 30 PvE** | `Level30PvE` |
   | **Stufe 50 PvP** | `Level50PvP` |
   | **Stufe 50 PvE** | `Level50PvE` |
   | **Stufe 70 PvP** | `Level70PvP` |
   | **Stufe 70 PvE** | `Level70PvE` |
   | **Benutzerdefiniert** | `Custom` |

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!NOTE]
> Einige Einstellungen gelten möglicherweise nicht mehr, nachdem die Speicherdatei zum ersten Mal erstellt wurde.

## Eigene Spielregeln einstellen

Solange eine Voreinstellung gewählt ist, gelten deren Spielregeln. Deine eigenen Spielregeln gelten nur, wenn im Feld **Voreinstellung der Spielregeln** die Auswahl **Keine (eigene Spielregeln)** steht. Das gilt auch, wenn Du eine eigene `ServerGameSettings.json` im Ordner `save-data/Settings` verwendest.

1. **Voreinstellung abschalten**\
   Wähle im **Config-Editor** im Bereich **Allgemein** im Feld **Voreinstellung der Spielregeln** die Auswahl **Keine (eigene Spielregeln)**.

2. **Spielregeln anpassen**\
   Passe die gewünschten Werte in den Bereichen **Spielregeln**, **PvP und Belagerung**, **Burgen**, **Raten und Kosten**, **Welt und Zeit**, **Werte von Vampiren und Gegnern** und **PvP-Zeitfenster** an. Der **Config-Editor** schreibt sie in die Datei `save-data/Settings/ServerGameSettings.json`.

3. **Server neu starten**\
   Speichere die Einstellungen und starte Deinen Server neu.

> [!TIP]
> Verschachtelte Einstellungen, die der **Config-Editor** nicht als eigene Felder anbietet, passt Du direkt in der Datei `save-data/Settings/ServerGameSettings.json` an. Stoppe Deinen Server vorher.
