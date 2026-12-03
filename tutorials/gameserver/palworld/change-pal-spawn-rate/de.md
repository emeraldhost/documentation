---
slug: "pal-spawnrate-aendern"
language: "de"
title: "So änderst Du die Pal-Spawnrate auf Deinem Palworld Server"
description: "Pal-Spawnrate auf einem Palworld Server ändern"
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
short_title: "Pal-Spawnrate ändern"
sort: 19
related: ["gameserver/palworld/change-pal-capture-rate", "gameserver/palworld/change-pal-damage", "gameserver/palworld/change-player-damage", "gameserver/palworld/change-server-name"]
---

Du kannst anpassen, wie viele Pals auf der Karte spawnen. Im Dashboard heißt die Einstellung **Häufigkeit wilder Pals**.

## Spawnrate im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellung finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Spielraten**. Dort findest Du die Einstellung **Häufigkeit wilder Pals**. Alternativ suchst Du oben im Suchfeld nach „wilder Pals“, im **Expertenmodus** auch nach dem Schlüssel `PalSpawnNumRate`.

3. **Wert ändern**\
   Trage den gewünschten Wert ein. Erlaubt sind `0,5` bis `3`, der Standardwert ist `1`. Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## Spawnrate per SFTP ändern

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

4. **Spawnrate anpassen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin den folgenden Eintrag und ändere nur den Wert:

   ```text
   PalSpawnNumRate=1.000000
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

**Beispiele:**

| Wert | Beschreibung |
|------|-------------|
| `0.5` | Weniger Pals |
| `1.0` | Standard |
| `2.0` | Doppelt so viele Pals |

> [!WARNING]
> Hohe Werte können die Performance des Servers beeinträchtigen.
