---
slug: "max-spieler-aendern"
language: "de"
title: "So änderst Du die maximale Spieleranzahl und reservierte Slots auf Deinem Squad 44 Server"
description: "Maximale Spieleranzahl und reservierte Slots auf einem Squad 44 Server ändern"
tags: []
date: "2026-04-28"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["squad-44"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Max Spieler ändern"
sort: 4
related: ["gameserver/squad-44/allow-team-change", "gameserver/squad-44/become-admin", "gameserver/squad-44/change-server-name", "gameserver/squad-44/create-backup"]
---

Du kannst die Anzahl der gleichzeitig erlaubten Spieler sowie die Anzahl der reservierten Slots für Admins und Whitelist-Spieler anpassen.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Werte anpassen**\
   Trage im Bereich **Allgemein** die gewünschten Werte in die folgenden Felder ein:
   - **Maximale Spieler**: die maximale Anzahl gleichzeitiger Spieler (`1` bis `100`, Standard `60`).
   - **Reservierte Plätze**: die Anzahl der Plätze, die für Admins und Spieler mit Reservierung frei bleiben (`0` bis `100`, Standard `0`).

4. **Server neu starten**\
   Speichere die Einstellungen und starte Deinen Server neu.

> [!NOTE]
> Reservierte Slots sind in der Gesamtanzahl der **Maximalen Spieler** enthalten. Beispiel: 80 maximale Spieler mit 5 reservierten Slots bedeutet, dass 75 reguläre Spieler beitreten können, die restlichen 5 Plätze sind nur für Admins und Whitelist-Spieler verfügbar.
