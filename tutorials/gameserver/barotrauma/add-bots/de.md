---
slug: "bots-hinzufuegen"
language: "de"
title: "So fügst Du Bots auf Deinem Barotrauma Server hinzu"
description: "Bots auf einem Barotrauma Server hinzufügen und konfigurieren"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["barotrauma"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Bots hinzufügen"
sort: 3
related: ["gameserver/barotrauma/add-admin", "gameserver/barotrauma/add-custom-ranks", "gameserver/barotrauma/add-mods", "gameserver/barotrauma/add-savegame"]
---

Bots spielen als Crewmitglieder mit und übernehmen Aufgaben wie das Steuern des U-Boots oder das Reparieren von Schäden. Das ist praktisch, wenn nur wenige Spieler online sind.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Bot-Anzahl einstellen**\
   Trage im Bereich **Runde und Spielmodus** im Feld **Bots** ein, wie viele Bots mitspielen sollen (`0` bis `16`, Standard `0`).

4. **Bot-Modus wählen**\
   Wähle im zweiten Feld **Bots** direkt darunter, wie die Bots erzeugt werden:

   | Auswahl | Beschreibung |
   |---------|--------------|
   | **Feste Anzahl** (Standard) | Es spielen immer so viele Bots mit, wie Du eingetragen hast |
   | **Freie Plätze auffüllen** | Bots ersetzen nur fehlende Spieler |

5. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!NOTE]
> Die Obergrenze für Bots steht als `MaxBotCount` in der Datei `serversettings.xml` (nach der Installation `16`). Diesen Wert gibt es nicht als Feld im **Config-Editor**. Du änderst ihn bei gestopptem Server per [SFTP](/tutorials/gameserver/establish-sftp-connection) oder im **Config-Editor** im **Expertenmodus** in der Datei im Rohformat.
