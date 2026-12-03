---
slug: "speicher-intervall-aendern"
language: "de"
title: "So änderst Du das Speicher-Intervall auf Deinem V Rising Server"
description: "Speicher-Intervall auf einem V Rising Server ändern"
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
short_title: "Speicher-Intervall ändern"
sort: 13
related: ["gameserver/v-rising/add-savegame", "gameserver/v-rising/change-game-settings", "gameserver/v-rising/change-server-description", "gameserver/v-rising/change-server-name"]
---

Du kannst einstellen, wie oft und wie viele automatische Speicherungen der Server erstellt.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Speicher-Einstellungen anpassen**\
   Passe im Bereich **Server und Speichern** die folgenden Felder an:

   | Feld | Beschreibung |
   |------|-------------|
   | **Automatisch speichern alle** | Zeit in Sekunden zwischen automatischen Speicherungen (Standard: `600`, also 10 Minuten, erlaubt `1` bis `3600`) |
   | **Aufbewahrte Spielstände** | Wie viele ältere Spielstände der Server aufhebt, bevor er die ältesten löscht (Standard: `50`, erlaubt `0` bis `200`) |

4. **Server neu starten**\
   Speichere die Einstellungen und starte Deinen Server neu.
