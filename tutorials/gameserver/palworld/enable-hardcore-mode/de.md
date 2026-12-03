---
slug: "hardcore-modus-aktivieren"
language: "de"
title: "So aktivierst Du den Hardcore-Modus auf Deinem Palworld Server"
description: "Hardcore-Modus auf einem Palworld Server aktivieren"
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
short_title: "Hardcore-Modus aktivieren"
sort: 12
related: ["gameserver/palworld/edit-server-config", "gameserver/palworld/enable-fast-travel", "gameserver/palworld/enable-pvp", "gameserver/palworld/enable-raids"]
---

Im Hardcore-Modus ist der Tod endgültig: Stirbt ein Spieler, wird sein Charakter gelöscht und er beginnt ganz von vorn. Zusätzlich kannst Du einstellen, dass Pals, die im Kampf sterben, dauerhaft verloren gehen.

## Hardcore-Modus im Config-Editor aktivieren

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellungen finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Gameplay**. Dort findest Du die Einstellungen **Hardcore** und **Pals gehen beim Tod verloren**. Alternativ suchst Du oben im Suchfeld nach „Hardcore“, im **Expertenmodus** auch nach dem Schlüssel `bHardcore`.

3. **Werte ändern**\
   Schalte **Hardcore** und, wenn gewünscht, **Pals gehen beim Tod verloren** ein. Beide sind standardmäßig aus. **Hardcore** trägt das Badge **Setzt Fortschritt zurück**, weil gestorbene Charaktere gelöscht werden. Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## Hardcore-Modus per SFTP aktivieren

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

4. **Hardcore-Modus aktivieren**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin die folgenden Einträge und ändere nur die Werte:

   ```text
   bHardcore=True
   bPalLost=True
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

## Alle Parameter

| Einstellung im Config-Editor | Eintrag in der Datei | Standard | Beschreibung |
|------------------------------|----------------------|----------|-------------|
| **Hardcore** | `bHardcore` | `False` | Stirbt ein Spieler, wird sein Charakter gelöscht |
| **Pals gehen beim Tod verloren** | `bPalLost` | `False` | Pals gehen beim Tod dauerhaft verloren |

> [!TIP]
> Du kannst die Einstellungen auch einzeln aktivieren, z.B. nur **Pals gehen beim Tod verloren** (`bPalLost=True`) ohne Hardcore-Modus.
