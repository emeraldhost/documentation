---
slug: "custom-welt-erstellen"
language: "de"
title: "So erstellst Du eine custom Welt auf Deinem RuneScape: Dragonwilds Server"
description: "Custom Welt auf einem RuneScape Dragonwilds Server erstellen"
tags: []
date: "2026-04-01"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["runescape-dragonwilds"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Custom Welt erstellen"
sort: 3
related: ["gameserver/runescape-dragonwilds/add-savegame", "gameserver/runescape-dragonwilds/create-backup", "gameserver/runescape-dragonwilds/download-savegame", "gameserver/runescape-dragonwilds/set-admin-password"]
---

Standardmäßig erstellt der Server automatisch eine Welt mit Standard-Einstellungen. Du kannst stattdessen eine Welt mit eigenen Einstellungen erstellen und auf den Server hochladen.

## Custom Welt erstellen

1. **Spiel starten**\
   Starte RuneScape: Dragonwilds lokal auf Deinem PC.

2. **Neue Welt erstellen**\
   Erstelle eine neue Welt und wähle die Option **Custom**. Im Tab **Advanced** kannst Du alle Einstellungen nach Deinen Wünschen anpassen.

3. **Welt betreten**\
   Betrete die Welt kurz, damit die Speicherdatei generiert wird. Verlasse die Welt anschließend wieder.

4. **Savegame finden**\
   Die erstellte `.sav`-Datei findest Du unter:

   ```text
   %LOCALAPPDATA%\RSDragonwilds\Saved\SaveGames
   ```

## Welt auf den Server hochladen

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Savegame hochladen**\
   Lade die `.sav`-Datei in folgendes Verzeichnis hoch:

   ```text
   /RSDragonwilds/Saved/SaveGames/
   ```

4. **Andere Spielstände entfernen**\
   Der Server lädt beim Start immer die zuletzt gespeicherte `.sav`-Datei in diesem Verzeichnis. Liegen dort weitere `.sav`-Dateien, lade sie auf Deinen PC herunter und lösche sie aus dem Verzeichnis, siehe [Andere Welt laden](/tutorials/gameserver/runescape-dragonwilds/reset-world#andere-welt-laden).

5. **Weltnamen eintragen (optional)**\
   Öffne den **Config-Editor** in der Verwaltung und trage im Bereich **Allgemein** im Feld **Weltname** den Dateinamen Deines Savegames (ohne `.sav`) ein. So stimmt der Name in der Verwaltung mit der geladenen Welt überein.

6. **Server starten**\
   Starte Deinen Server. Die custom Welt wird nun geladen.

> [!NOTE]
> Der Server lädt beim Start immer die zuletzt gespeicherte `.sav`-Datei im Ordner `SaveGames`. Eine bereits vorhandene Welt wird durch das Hochladen nicht gelöscht. Entferne sie deshalb wie in Schritt 4 beschrieben, damit Deine neue Welt geladen wird.
