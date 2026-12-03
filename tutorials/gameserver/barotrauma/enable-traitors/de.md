---
slug: "traitors-aktivieren"
language: "de"
title: "So aktivierst Du Traitors auf Deinem Barotrauma Server"
description: "Traitors auf einem Barotrauma Server aktivieren"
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
short_title: "Traitors aktivieren"
sort: 17
related: ["gameserver/barotrauma/join-server", "gameserver/barotrauma/enable-karma", "gameserver/barotrauma/kick-ban-players", "gameserver/barotrauma/set-server-password"]
---

Du kannst den Traitor-Modus direkt im Spiel als Admin über die Spielmodus-Einstellungen aktivieren.

1. **Spiel als Admin betreten**\
   Tritt Deinem Server bei und stelle sicher, dass Du Admin-Rechte hast.

2. **Spielmodus-Einstellungen öffnen**\
   Öffne die **Game Mode Settings** im Server-Menü.

3. **Traitor Settings öffnen**\
   Navigiere zu den **Traitor Settings**.

4. **Traitor-Wahrscheinlichkeit einstellen**\
   Setze die **Traitor Probability** auf einen Wert größer als **0**, um Traitors zu aktivieren.

5. **Maximales Gefahrenlevel einstellen**\
   Lege das **Max Danger Level** fest, um die maximale Schwierigkeit der Traitor-Missionen zu bestimmen.

6. **Mindestanzahl an Spielern festlegen**\
   Stelle die Mindestanzahl an Spielern ein, ab der ein Traitor ausgewählt werden kann.

7. **Runde starten**\
   Übernimm die Einstellungen, indem Du eine neue Runde startest.

> [!NOTE]
> Die Traitor-Einstellungen gelten ab der nächsten Runde. Je höher die Traitor Probability, desto wahrscheinlicher wird ein Spieler zum Verräter.

> [!TIP]
> Beginne mit einer niedrigen Traitor Probability und erhöhe sie nach und nach, bis die Balance für Deine Gruppe passt.

> [!NOTE]
> **Alternative im Config-Editor**\
> Die Wahrscheinlichkeit für Verräter kannst Du auch in der Verwaltung im **Config-Editor** einstellen. Wechsle dafür in den **Expertenmodus** und trage im Bereich **Gameplay und Respawn** im Feld **Wahrscheinlichkeit für Verräter** einen Wert von `0` (nie) bis `1` (jede Runde) ein. Nach der Installation steht hier `0`, Verräter sind also ausgeschaltet.
