---
slug: "vac-aktivieren"
language: "de"
title: "So aktivierst oder deaktivierst Du VAC auf Deinem Conan Exiles Server"
description: "VAC auf einem Conan Exiles Server aktivieren oder deaktivieren"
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
short_title: "VAC aktivieren"
sort: 15
related: ["gameserver/conan-exiles/enable-battleye", "gameserver/conan-exiles/enable-pvp", "gameserver/conan-exiles/join-server", "gameserver/conan-exiles/kick-ban-players"]
---

VAC (Valve Anti-Cheat) stellst Du in der Datei `ServerSettings.ini` ein. Im **Config-Editor** gibt es dafür kein eigenes Feld. Ist VAC aktiv, können Spieler mit einem VAC-Bann Deinem Server nicht beitreten.

> [!TIP]
> Du kannst die Datei auch mit einem FTP-Programm bearbeiten. Hier findest Du eine Anleitung, wie Du eine [SFTP-Verbindung herstellst](/tutorials/gameserver/establish-sftp-connection).

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung. Der Server schreibt seine Einstellungen beim Herunterfahren in die Datei zurück, eine Änderung bei laufendem Server ginge dabei verloren.

2. **Datei öffnen**\
   Öffne im **Datei-Browser** die Datei `ServerSettings.ini`.
   - Pfad: `ConanSandbox/Saved/Config/WindowsServer/ServerSettings.ini`

   Die Datei entsteht beim ersten Start Deines Servers.

3. **VAC einstellen**\
   Setze im Abschnitt `[ServerSettings]` den Eintrag `IsVACEnabled` auf den gewünschten Wert. Fehlt der Eintrag, füge ihn hinzu:

   ```ini
   [ServerSettings]
   IsVACEnabled=True
   ```

   | Wert | Beschreibung |
   |------|-------------|
   | `True` | VAC aktiviert (Standard) |
   | `False` | VAC deaktiviert |

4. **Server starten**\
   Speichere die Datei und starte Deinen Server.
