---
slug: "server-region-aendern"
language: "de"
title: "So änderst Du die Server Region auf Deinem Conan Exiles Server"
description: "Server Region auf einem Conan Exiles Server ändern"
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
short_title: "Server Region ändern"
sort: 13
related: ["gameserver/conan-exiles/change-server-community", "gameserver/conan-exiles/change-server-name", "gameserver/conan-exiles/create-backup", "gameserver/conan-exiles/download-savegame"]
---

Die Serverregion wirkt sich darauf aus, wie Dein Server in der Serverliste gefiltert wird. Wähle eine Region, um Spielern zu helfen, einen Server in ihrer Nähe zu finden.

Die Region stellst Du in der Datei `ServerSettings.ini` ein. Im **Config-Editor** gibt es dafür kein eigenes Feld.

> [!TIP]
> Du kannst die Datei auch mit einem FTP-Programm bearbeiten. Hier findest Du eine Anleitung, wie Du eine [SFTP-Verbindung herstellst](/tutorials/gameserver/establish-sftp-connection).

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung. Der Server schreibt seine Einstellungen beim Herunterfahren in die Datei zurück, eine Änderung bei laufendem Server ginge dabei verloren.

2. **Datei öffnen**\
   Öffne im **Datei-Browser** die Datei `ServerSettings.ini`.
   - Pfad: `ConanSandbox/Saved/Config/WindowsServer/ServerSettings.ini`

   Die Datei entsteht beim ersten Start Deines Servers.

3. **Region eintragen**\
   Setze im Abschnitt `[ServerSettings]` den Eintrag `serverRegion` auf den gewünschten Wert. Fehlt der Eintrag, füge ihn hinzu:

   ```ini
   [ServerSettings]
   serverRegion=0
   ```

   | Wert | Region |
   |------|--------|
   | `0` | Europa (Standard) |
   | `1` | Nordamerika |
   | `2` | Asien |
   | `3` | Australien |
   | `4` | Südamerika |
   | `5` | Japan |

4. **Server starten**\
   Speichere die Datei und starte Deinen Server.
