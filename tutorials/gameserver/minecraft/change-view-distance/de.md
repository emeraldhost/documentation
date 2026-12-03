---
slug: "view-distance-aendern"
language: "de"
title: "So änderst Du die View-Distance auf einem Minecraft Java Edition Server"
description: "Die Sichtweite (view-distance) eines Minecraft Java Edition Servers im Config-Editor oder per SFTP ändern"
tags: []
date: "2025-05-19"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "View-Distance ändern"
sort: 28
related: ["gameserver/use-config-editor", "gameserver/minecraft/change-simulation-distance", "gameserver/minecraft/improve-performance", "gameserver/establish-sftp-connection"]
---

Die View-Distance legt fest, wie weit Spieler die Welt Deines Minecraft Servers sehen. Im Dashboard heißt die Einstellung **Sichtweite** und Du änderst sie im **Config-Editor**, ohne eine Datei von Hand zu bearbeiten.

## Was ist die View-Distance?

Die `view-distance` bestimmt, **wie viele Chunks der Server lädt und an die Clients sendet**. Ein Chunk ist in Minecraft ein Bereich von 16x16 Blöcken. Bei einer View-Distance von 10 sendet der Server in jede Richtung 10 Chunks rund um den Chunk des Spielers, also ein Quadrat von 21x21 Chunks.

> [!NOTE]
> **Tiere, Pflanzen oder Redstone stehen still?**\
> Dafür ist nicht die Sichtweite, sondern die [Simulationsweite](/tutorials/gameserver/minecraft/change-simulation-distance) (`simulation-distance`) zuständig. Sie legt fest, bis wohin Tiere, Pflanzen und Redstone weiterlaufen. Wähle sie nicht größer als die Sichtweite.

## Auswirkungen auf den Server

- Höhere Werte ermöglichen eine größere Weltsicht.
- Jeder Chunk mehr kostet spürbar Arbeitsspeicher.
- Je mehr Spieler gleichzeitig online sind, desto stärker wird der Server belastet.
- Zu hohe Werte können zu Rucklern, Verbindungsproblemen oder hoher RAM-Auslastung führen.

## View-Distance im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Sichtweite finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Welt**. Dort findest Du die Einstellung **Sichtweite**. Alternativ suchst Du oben im Suchfeld nach „Sichtweite“, im **Expertenmodus** auch nach dem Schlüssel `view-distance`.

3. **Wert ändern**\
   Trage den gewünschten Wert ein. Erlaubt sind 3 bis 32 Chunks, der Standardwert ist `10` („Standard: 10“). Unten erscheint die Leiste **Ungespeicherte Änderungen**.

   ![Config-Editor, Suche „Sichtweite“, Karte „Welt“: das Feld „Sichtweite“ mit dem Wert 12 ist markiert](images/01-sichtweite.webp)

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `server.properties` beim Stoppen überschreibt.

   ![Dialog „Änderungen speichern“ mit der Änderung „Sichtweite“ von 10 auf 12 Chunks; die Auswahl unter „Beim Speichern“ (1) und der Button „Stoppen, speichern und starten“ (2) sind markiert](images/02-aenderungen-speichern.webp)

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr zu Modi, Suche und Speichern findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## View-Distance per SFTP ändern

Möchtest Du die Datei lieber selbst bearbeiten, geht das auch per SFTP.

> [!WARNING]
> Stoppe Deinen Server, bevor Du die `server.properties` bearbeitest. Der Server überschreibt die Datei beim Stoppen, eine Änderung am laufenden Server geht dabei verloren.

1. **Server stoppen**\
   Klicke in der Verwaltung Deines Servers rechts in der Kopfzeile auf **Stoppen** und bestätige. Warte, bis der Server offline ist. Mehr dazu in [Übersicht und Start/Stopp](/tutorials/gameserver/server-overview-and-power).

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server und öffne die Datei `server.properties`.

3. **Eintrag ändern**\
   Suche den Eintrag `view-distance` und ändere den Wert, z.B.:

   ```properties
   view-distance=10
   ```

4. **Server starten**\
   Speichere die Datei und klicke in der Kopfzeile auf **Starten**.

## Hinweis zur Client-Seite

Die View-Distance des Servers ist die **Obergrenze**: Der Client kann nicht weiter sehen, als der Server an ihn sendet. Damit Spieler die volle Sichtweite auch angezeigt bekommen, muss zusätzlich die Render-Distanz in ihren eigenen Spieleinstellungen hoch genug eingestellt sein.

> [!TIP]
> Wenn etwas nicht klappt, öffne im Dashboard ein Support-Ticket. Weitere Tipps für einen flüssigen Server findest Du in [Performance verbessern](/tutorials/gameserver/minecraft/improve-performance).
