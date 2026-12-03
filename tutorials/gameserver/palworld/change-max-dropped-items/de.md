---
slug: "max-dropped-items-aendern"
language: "de"
title: "So änderst Du die maximale Anzahl an gedropten Items auf Deinem Palworld Server"
description: "Maximale Anzahl an gedropten Items auf einem Palworld Server ändern"
tags: []
date: "2026-02-28"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["palworld"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Max Dropped Items ändern"
sort: 15
related: ["gameserver/palworld/change-guild-settings", "gameserver/palworld/change-hp-regeneration", "gameserver/palworld/change-pal-capture-rate", "gameserver/palworld/change-pal-damage"]
---

Du kannst festlegen, wie viele Items gleichzeitig auf dem Boden liegen dürfen. Im Dashboard heißt die Einstellung **Liegende Gegenstände** und steht im **Expertenmodus**.

## Limit im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellung finden**\
   Wechsle oben in den **Expertenmodus** und klicke links unter **Einstellungen** auf die Kategorie **Welt und Basen**. Dort findest Du die Einstellung **Liegende Gegenstände**. Alternativ suchst Du oben im Suchfeld nach „Liegende Gegenstände“ oder nach dem Schlüssel `DropItemMaxNum`.

3. **Wert ändern**\
   Trage den gewünschten Wert ein. Erlaubt sind `100` bis `10000`, der Standardwert ist `3000`. Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

> [!NOTE]
> Wie lange liegende Gegenstände bleiben, bevor sie verschwinden, stellst Du in derselben Kategorie unter **Liegende Gegenstände verschwinden nach** ein (Standard: `0,5` Stunden). Diesen Wert schreibt die Verwaltung bei jedem Start in die `PalWorldSettings.ini`, eine Änderung an `DropItemAliveMaxHours` direkt in der Datei hat deshalb keine Wirkung.

## Limit per SFTP ändern

> [!WARNING]
> Stelle sicher, dass Dein Server gestoppt ist, bevor Du die Config-Datei bearbeitest. Änderungen an der `PalWorldSettings.ini` werden sonst vom Spiel überschrieben.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Config-Datei öffnen**\
   Öffne die Datei `PalWorldSettings.ini` unter:

   ```text
   /Pal/Saved/Config/LinuxServer/PalWorldSettings.ini
   ```

4. **Limit anpassen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin den folgenden Eintrag und ändere nur den Wert:

   ```text
   DropItemMaxNum=3000
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

**Beispiele:**

| Wert | Beschreibung |
|------|-------------|
| `1000` | Weniger Items auf dem Boden |
| `3000` | Standard |
| `5000` | Mehr Items auf dem Boden |

> [!WARNING]
> Hohe Werte können die Performance des Servers beeinträchtigen.
