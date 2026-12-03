---
slug: "savegame-hinzufuegen"
language: "de"
title: "So lädst Du ein Savegame auf Deinen Conan Exiles Server hoch"
description: "Savegame auf einen Conan Exiles Server hochladen"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["conan-exiles"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame hinzufügen"
sort: 9
related: ["gameserver/conan-exiles/add-admin", "gameserver/conan-exiles/add-mods", "gameserver/conan-exiles/change-map", "gameserver/conan-exiles/change-max-players"]
---

Du kannst Dein lokales Savegame auf Deinen Server übertragen und dort weiterspielen. Seit Conan Exiles Enhanced hat Dein Server genau eine Welt, gespeichert in der Datei `game_0.db` im Ordner `ConanSandbox/Saved/`. Die Insel Siptah ist Teil dieser Welt.

> [!WARNING]
> Beim Hochladen wird das bestehende Savegame auf dem Server überschrieben. Erstelle vorher ein Backup, falls Du das aktuelle Savegame behalten möchtest.

## Über die Verwaltung

1. **Welten öffnen**\
   Öffne die Verwaltung Deines Servers und navigiere zu **Welten**.

2. **Savegame hochladen**\
   Klicke auf **Ersetzen** (oder auf **Hochladen**, wenn auf dem Server noch keine Welt liegt) und wähle Deine `.db`-Datei oder ein `.zip`-Archiv damit aus. Heißt Deine Datei `game.db` oder `game_1.db`, `game_2.db` usw., wird sie automatisch in `game_0.db` umbenannt.

3. **Server starten**\
   Zum Ersetzen wird Dein Server gestoppt. Starte ihn danach, falls er nicht von selbst wieder startet.

## Per SFTP

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Savegame hochladen**\
   Benenne Deine Savegame-Datei in `game_0.db` um und lade sie in folgendes Verzeichnis auf dem Server hoch:

   ```text
   /ConanSandbox/Saved/game_0.db
   ```

   Gehören zu Deinem Savegame die Dateien `game_0.db-wal` und `game_0.db-shm` (bzw. mit dem Namen Deiner Datei), benenne sie genauso um und lade sie mit hoch.

4. **Server starten**\
   Starte Deinen Server. Dein Savegame wird nun geladen.

> [!TIP]
> Dein lokales Savegame findest Du auf Deinem PC im Conan Exiles Installationsverzeichnis unter `ConanSandbox/Saved/`.

> [!NOTE]
> Alte Spielstände der früher eigenständigen Map Isle of Siptah (`DLC_Siptah.db`) lassen sich nicht übernehmen.
