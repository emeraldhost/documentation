---
slug: "todesstrafe-deaktivieren"
language: "de"
title: "So deaktivierst Du die Todesstrafe auf Deinem Palworld Server"
description: "Todesstrafe auf einem Palworld Server deaktivieren"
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
short_title: "Todesstrafe deaktivieren"
sort: 31
related: ["gameserver/palworld/change-xp-rate", "gameserver/palworld/create-backup", "gameserver/palworld/download-savegame", "gameserver/palworld/edit-server-config"]
---

Du kannst einstellen, was Spieler beim Tod verlieren. Im Dashboard heißt die Einstellung **Verlust beim Tod**.

## Todesstrafe im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellung finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Gameplay**. Dort findest Du die Einstellung **Verlust beim Tod**. Alternativ suchst Du oben im Suchfeld nach „Verlust beim Tod“, im **Expertenmodus** auch nach dem Schlüssel `DeathPenalty`.

3. **Wert ändern**\
   Wähle, was Spieler beim Tod fallen lassen. Standard ist **Gegenstände**. Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## Todesstrafe per SFTP ändern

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

4. **Todesstrafe anpassen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin den folgenden Eintrag und ändere nur den Wert:

   ```text
   DeathPenalty=None
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

**Verfügbare Werte:**

| Auswahl im Config-Editor | Wert in der Datei | Beschreibung |
|--------------------------|-------------------|-------------|
| **Nichts** | `None` | Kein Verlust beim Tod |
| **Gegenstände** | `Item` | Nur Items verlieren (Standard) |
| **Gegenstände und Ausrüstung** | `ItemAndEquipment` | Items und Ausrüstung verlieren |
| **Alles inklusive Pals** | `All` | Alles verlieren (Items, Ausrüstung und Pals im Team) |

> [!NOTE]
> Seit dem 1.0-Release ist der Standardwert `Item`, die Server-Standardwerte wurden an den Normal-Schwierigkeitsgrad des Einzelspielermodus angeglichen. Auf Servern, die vor 1.0 erstellt wurden, gilt weiterhin der in der Config eingetragene Wert (früherer Standard: `All`).
