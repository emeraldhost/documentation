---
slug: "simulation-distance-aendern"
language: "de"
title: "So änderst Du die Simulation-Distance auf einem Minecraft Java Edition Server"
description: "Simulation-Distance auf einem Minecraft Java Edition Server im Config-Editor oder in der server.properties ändern"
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
short_title: "Simulation-Distance ändern"
sort: 29
related: ["gameserver/use-config-editor", "gameserver/minecraft/change-view-distance", "gameserver/minecraft/improve-performance", "gameserver/minecraft/change-difficulty"]
---

Die Simulation-Distance (`simulation-distance`) legt fest, wie weit rund um die Spieler die Welt aktiv weiterläuft. Im **Config-Editor** heißt die Einstellung **Simulationsweite**. Du änderst sie dort mit wenigen Klicks oder direkt in der Datei `server.properties`.

## Was ist die Simulation-Distance?

Die `simulation-distance` bestimmt, **in welchem Radius rund um den Spieler Entities und Spielmechaniken aktiv getickt werden**. Angegeben wird sie in Chunks. Das umfasst:

- **Mobs und Tiere**, sie werden nur in diesem Bereich bewegt
- **Redstone-Schaltungen**
- **Mob-Spawning**
- **Pflanzenwachstum** und Ticks von Feuer, Wasser, Tropfstein etc.

Chunks außerhalb der Simulation-Distance werden zwar noch geladen (solange sie in der [`view-distance`](/tutorials/gameserver/minecraft/change-view-distance) liegen), sind aber sozusagen „eingefroren“.

## Auswirkungen auf den Server

- Zu niedrige Werte führen dazu, dass Farmen, Redstone und Mobs schon in geringer Entfernung zum Spieler nicht mehr aktiv sind.
- Höhere Werte bedeuten mehr Serverlast, besonders bei vielen Spielern oder umfangreichen Systemen.
- Wähle die Simulation-Distance nicht größer als die [View-Distance](/tutorials/gameserver/minecraft/change-view-distance) (im Config-Editor **Sichtweite**).

## Simulation-Distance im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Kategorie Welt wählen**\
   Klicke links unter **Einstellungen** auf **Welt**. Die Einstellung **Simulationsweite** wird schon angezeigt, wenn **Einfacher Modus** gewählt ist. Alternativ suchst Du über das Suchfeld oben nach „Simulationsweite“.

3. **Wert ändern**\
   Trage den gewünschten Wert ein oder passe ihn mit den Buttons `-` und `+` an. Der Config-Editor zeigt Dir den Bereich `3` bis `32` Chunks und den Standardwert `10`.

   ![Config-Editor, Suche „Simulationsweite“, Karte „Welt“: das Feld „Simulationsweite“ mit dem Wert 8 ist markiert](images/01-simulationsweite.webp)

4. **Prüfen und speichern**\
   Klicke in der Leiste **Ungespeicherte Änderungen** auf **Prüfen und speichern**. Ist Dein Server gestoppt, wird die Änderung direkt gespeichert und gilt beim nächsten Start.

5. **Speicherart wählen**\
   Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**. Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**.

   ![Dialog „Änderungen speichern“ mit den Optionen unter „Beim Speichern“ (1), „Neu starten“ ist gewählt, „Ohne Neustart“ gesperrt, und dem Button „Stoppen, speichern und starten“ (2)](images/02-aenderungen-speichern.webp)

> [!NOTE]
> Die Option **Ohne Neustart** ist bei dieser Einstellung gesperrt. Die Simulation-Distance steht in der `server.properties`, und die überschreibt Dein Server beim Stoppen. Deshalb wird er vor dem Speichern gestoppt.

Mehr zu Modi, Kategorien und Speicherarten findest Du in der Anleitung [Config-Editor nutzen](/tutorials/gameserver/use-config-editor).

## Simulation-Distance in der server.properties ändern

1. **Server stoppen**\
   Stoppe Deinen Server, bevor Du die Datei bearbeitest. Sonst kann er Deine Änderung beim Stoppen wieder überschreiben.

2. **server.properties öffnen**\
   Öffne die Datei `server.properties` im [Datei-Browser](/tutorials/gameserver/use-file-browser) oder verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Eintrag suchen**\
   Suche nach folgendem Eintrag:

   ```properties
   simulation-distance=10
   ```

4. **Wert ändern**\
   Ändere den Wert nach Wunsch (z.B. `8` oder `12`).

   ![Datei server.properties im Dialog „Datei bearbeiten“ mit der Zeile simulation-distance=8, der Cursor steht in dieser Zeile, der Button „Speichern“ ist markiert](images/03-server-properties-simulation-distance.webp)

5. **Server starten**\
   Speichere die Datei und starte Deinen Server wieder.

> [!TIP]
> Merkst Du nach einer Änderung Ruckler oder eine hohe Serverlast, setze die Simulation-Distance wieder auf einen niedrigeren Wert. Weitere Tipps findest Du unter [Performance verbessern](/tutorials/gameserver/minecraft/improve-performance).
