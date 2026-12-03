---
slug: "speicher-intervall-aendern"
language: "de"
title: "So änderst Du das Speicher-Intervall auf Deinem Soulmask Server"
description: "Speicher-Intervall auf einem Soulmask Server ändern"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["soulmask"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Speicher-Intervall ändern"
sort: 15
related: ["gameserver/soulmask/kick-ban-players", "gameserver/soulmask/set-admin-password", "gameserver/soulmask/set-server-password", "gameserver/soulmask/setup-shifting-sands"]
---

Du kannst einstellen, wie oft der Server den Spielstand sichert. Es gibt zwei Intervalle:

- **Weltstand sichern alle** – Wie oft der Server den Zustand der Welt im Arbeitsspeicher sichert
- **Auf die Festplatte schreiben alle** – Wie oft der Server die Welt fest in die Datei `world.db` auf der Festplatte schreibt

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Intervalle anpassen**\
   Passe im Bereich **Welt und Speichern** die Werte in den folgenden Feldern an (Angabe in Sekunden, jeweils `60` bis `7200`):

   | Feld | Standard | Beschreibung |
   |------|----------|-------------|
   | **Weltstand sichern alle** | `600` (10 Minuten) | Sichert den Weltzustand im Arbeitsspeicher |
   | **Auf die Festplatte schreiben alle** | `900` (15 Minuten) | Schreibt die Welt in die Datei `world.db`. Was danach passiert, geht bei einem Absturz verloren. |

4. **Server neu starten**\
   Speichere die Einstellungen und starte Deinen Server neu.

> [!TIP]
> Niedrigere Werte bedeuten häufigere Speicherung und weniger Datenverlust bei einem Absturz, können aber die Performance beeinflussen. Für die meisten Server sind die Standardwerte empfehlenswert.
