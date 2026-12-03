---
slug: "server-community-aendern"
language: "de"
title: "So änderst Du die Server Community auf Deinem Conan Exiles Server"
description: "Server Community auf einem Conan Exiles Server ändern"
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
short_title: "Server Community ändern"
sort: 11
related: ["gameserver/conan-exiles/change-map", "gameserver/conan-exiles/change-max-players", "gameserver/conan-exiles/change-server-name", "gameserver/conan-exiles/change-server-region"]
---

Die Community wirkt sich darauf aus, wie Dein Server in der Serverliste gefiltert wird. Wähle eine Community, damit Spieler einen Server finden, der ihrem Spielstil entspricht.

Die Community stellst Du in der Datei `ServerSettings.ini` ein. Im **Config-Editor** gibt es dafür kein eigenes Feld.

> [!TIP]
> Du kannst die Datei auch mit einem FTP-Programm bearbeiten. Hier findest Du eine Anleitung, wie Du eine [SFTP-Verbindung herstellst](/tutorials/gameserver/establish-sftp-connection).

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung. Der Server schreibt seine Einstellungen beim Herunterfahren in die Datei zurück, eine Änderung bei laufendem Server ginge dabei verloren.

2. **Datei öffnen**\
   Öffne im **Datei-Browser** die Datei `ServerSettings.ini`.
   - Pfad: `ConanSandbox/Saved/Config/WindowsServer/ServerSettings.ini`

   Die Datei entsteht beim ersten Start Deines Servers.

3. **Community eintragen**\
   Setze im Abschnitt `[ServerSettings]` den Eintrag `ServerCommunity` auf den gewünschten Wert. Fehlt der Eintrag, füge ihn hinzu:

   ```ini
   [ServerSettings]
   ServerCommunity=1
   ```

   | Wert | Community |
   |------|-------------|
   | `0` | Keine (Standard) |
   | `1` | Purist |
   | `2` | Relaxed (entspannt) |
   | `3` | Hardcore |
   | `4` | Role Playing (Rollenspiel) |
   | `5` | Experimental (experimentell) |

4. **Server starten**\
   Speichere die Datei und starte Deinen Server.
