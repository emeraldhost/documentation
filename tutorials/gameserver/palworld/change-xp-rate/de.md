---
slug: "xp-rate-aendern"
language: "de"
title: "So änderst Du die XP-Rate auf Deinem Palworld Server"
description: "XP-Rate auf einem Palworld Server ändern"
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
short_title: "XP-Rate ändern"
sort: 33
related: ["gameserver/palworld/change-structure-damage", "gameserver/palworld/change-work-speed", "gameserver/palworld/create-backup", "gameserver/palworld/disable-death-penalty"]
---

Du kannst den Erfahrungspunkte-Multiplikator anpassen, um schneller oder langsamer zu leveln. Im Dashboard heißt die Einstellung **Erfahrungsrate** und gilt für Spieler und Pals.

## XP-Rate im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellung finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Spielraten**. Dort findest Du die Einstellung **Erfahrungsrate**. Alternativ suchst Du oben im Suchfeld nach „Erfahrung“, im **Expertenmodus** auch nach dem Schlüssel `ExpRate`.

3. **Wert ändern**\
   Trage den gewünschten Wert ein. Erlaubt sind `0,1` bis `20`, der Standardwert ist `1`. Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

**Beispiele:**

| Wert | Beschreibung |
|------|-------------|
| `0.5` | Halbe XP |
| `1.0` | Standard |
| `2.0` | Doppelte XP |
| `5.0` | 5-fache XP |

## XP-Rate per SFTP ändern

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

4. **XP-Rate anpassen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin den Eintrag `ExpRate` und ändere nur die Zahl:

   ```text
   ExpRate=1.000000
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.
