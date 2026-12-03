---
slug: "savegame-hinzufuegen"
language: "de"
title: "So fügst Du ein Savegame zu Deinem Icarus Server hinzu"
description: "Savegame auf einem Icarus Server hinzufügen"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["icarus"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame hinzufügen"
sort: 5
related: ["gameserver/icarus/change-max-players", "gameserver/icarus/change-server-name", "gameserver/icarus/create-backup", "gameserver/icarus/download-savegame"]
---

Du kannst einen lokalen Prospect auf Deinen Server übertragen, um mit einem bestehenden Spielstand weiterzuspielen.

## Lokales Savegame finden

1. **Savegame-Ordner öffnen**\
   Drücke `Windows-Taste + R`, gib folgenden Pfad ein und bestätige mit Enter:

   ```text
   %LOCALAPPDATA%\ICARUS\Saved\PlayerData
   ```

2. **Zum Prospects-Ordner navigieren**\
   Öffne Deinen SteamID64-Ordner und navigiere dort in den Ordner `Prospects`.

3. **Prospect-Datei identifizieren**\
   Dein Spielstand ist eine Datei im Format `<DeinProspect>.json`. Notiere Dir den genauen Dateinamen.

## Savegame hochladen und anwenden

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Prospect hochladen**\
   Lade die Datei `<DeinProspect>.json` in folgendes Verzeichnis hoch:

   ```text
   /Icarus/Saved/PlayerData/DedicatedServer/Prospects/
   ```

4. **Prospect auswählen**\
   Öffne in der Verwaltung den **Config-Editor** und trage im Bereich **Prospektionen** im Feld **Prospektion laden** den Dateinamen Deines Prospects ohne `.json` ein, also `<DeinProspect>`. Speichere die Einstellung.

   > [!NOTE]
   > Das Feld schreibt den Wert `LoadProspect` in die Datei `/Icarus/Saved/Config/WindowsServer/ServerSettings.ini`. Benenne die Prospect-Datei nicht um, sonst lädt Icarus sie nicht mehr.

5. **Server starten**\
   Starte Deinen Server über die Verwaltung.

> [!WARNING]
> Starte den Server einmal und erstelle über den Client einen neuen Prospect, bevor Du ein eigenes Savegame zum ersten Mal hochlädst. Erst dann wird die nötige Verzeichnisstruktur auf dem Server erzeugt.

> [!WARNING]
> Stelle sicher, dass die Version Deines Savegames mit der Serverversion übereinstimmt. Saves älterer Versionen können zu Fehlern oder inkompatiblen Daten führen.
