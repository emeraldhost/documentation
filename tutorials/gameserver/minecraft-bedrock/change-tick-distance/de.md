---
slug: "tick-distance-aendern"
language: "de"
title: "So änderst Du die Tick-Distance auf Deinem Minecraft Bedrock Server"
description: "Minecraft Bedrock Edition Tick Distance richtig anpassen - Anleitung für Deinen Minecraft Server zur Optimierung der Performance."
tags: []
date: "2025-06-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["minecraft-bedrock"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Tick-Distance ändern"
sort: 10
related: ["gameserver/minecraft-bedrock/add-behavior-und-resource-packs", "gameserver/minecraft-bedrock/change-view-distance", "gameserver/minecraft-bedrock/change-world-border", "gameserver/minecraft-bedrock/change-world-seed"]
---

## Was ist die Tick-Distance?

Die `tick-distance` bestimmt, **in welchem Radius rund um den Spieler Entities und Spielmechaniken aktiv getickt werden**. Das umfasst:

- **Andere Spieler und Mobs** – sie werden nur in diesem Bereich bewegt und angezeigt
- **Redstone-Schaltungen**
- **Mob-Spawning**
- **Pflanzenwachstum** und Ticks von Feuer, Wasser, Tropfstein etc.

Chunks außerhalb der Tick-Distance werden zwar noch geladen (solange sie in der [`view-distance`](/tutorials/gameserver/minecraft-bedrock/change-view-distance) liegen), sind aber sozusagen „eingefroren“.

> [!WARNING]
> **Spieler werden erst aus der Nähe sichtbar?**\
> Das ist der häufigste Fall: Steht die Tick-Distance zu niedrig (z.B. auf `4`), erscheinen andere Spieler und Entities erst, wenn sie sich sehr nah befinden. Setze den Wert testweise auf `8`–`10` und starte den Server neu.

## Auswirkungen auf den Server

- Zu niedrige Werte führen dazu, dass Farmen, Redstone, Mobs oder Spieler außerhalb des Spielers nicht aktiv sind.
- Höhere Werte bedeuten mehr Serverlast, besonders bei vielen Spielern oder umfangreichen Systemen.

## Tick-Distance ändern

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Minecraft Bedrock Edition Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Wert ändern**\
   Trage in der Gruppe **Netzwerk und Leistung** im Feld **Simulationsweite** den gewünschten Wert ein (z.B. `8` oder `6`). Erlaubt sind Werte von `4` bis `12` Chunks.

4. **Speichern und neu starten**\
   Klicke auf **Prüfen und speichern** und wähle **Neu starten**, damit die Änderung aktiv wird.

Der Config-Editor schreibt den Wert als `tick-distance` in die Datei `server.properties`.

> [!TIP]
> **Empfehlung**
>
> - `4` → Standard-Einstellung
> - `6`–`8` → Ausgewogen zwischen Farmen & Welterkundung
> - `10`–`12` → Nur bei starker Serverleistung

## Hinweis zur Client-Seite

Damit Spieler tatsächlich die volle Sichtweite haben, sollten sie auch in ihren **Video-Einstellungen** die **Render-Distanz** hoch genug setzen. Sonst sehen sie nur einen Ausschnitt der vom Server gesendeten Welt – unabhängig davon, was Du serverseitig einstellst.
