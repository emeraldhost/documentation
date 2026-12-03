---
slug: "fast-travel-aktivieren"
language: "de"
title: "So aktivierst oder deaktivierst Du Fast Travel auf Deinem Palworld Server"
description: "Fast Travel auf einem Palworld Server aktivieren oder deaktivieren"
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
short_title: "Fast Travel aktivieren"
sort: 9
related: ["gameserver/palworld/download-savegame", "gameserver/palworld/edit-server-config", "gameserver/palworld/enable-hardcore-mode", "gameserver/palworld/enable-pvp"]
---

Du kannst einstellen, ob Spieler die Schnellreise-Funktion nutzen können. Im Dashboard heißt die Einstellung **Schnellreise**.

## Fast Travel im Config-Editor einstellen

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellung finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Gameplay**. Dort findest Du die Einstellung **Schnellreise**. Alternativ suchst Du oben im Suchfeld nach „Schnellreise“, im **Expertenmodus** auch nach dem Schlüssel `bEnableFastTravel`.

3. **Wert ändern**\
   Schalte **Schnellreise** ein oder aus. Standard ist an. Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## Fast Travel per SFTP einstellen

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

4. **Fast Travel einstellen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin den folgenden Eintrag und ändere nur den Wert:

   ```text
   bEnableFastTravel=True
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

| Wert | Beschreibung |
|------|-------------|
| `True` | Fast Travel aktiviert (Standard) |
| `False` | Fast Travel deaktiviert |
