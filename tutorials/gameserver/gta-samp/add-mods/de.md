---
slug: "mods-hinzufuegen"
language: "de"
title: "So fügst Du Mods zu Deinem GTA San Andreas Server hinzu"
description: "Gamemodes, Filterscripts und Plugins auf einem GTA San Andreas Server hinzufügen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["gta-samp"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Mods hinzufügen"
sort: 3
related: ["gameserver/gta-samp/add-admin", "gameserver/gta-samp/create-backup", "gameserver/gta-samp/join-server", "gameserver/gta-samp/kick-ban-players"]
---

Ein SA-MP-Server hat kein klassisches Mod-System. Erweitert wird er über drei Wege:

| Weg | Was es ist | Zielordner |
|-----|------------|------------|
| **Gamemode** | Das Hauptskript, das bestimmt, was auf dem Server passiert (Rollenspiel, Rennen, Freeroam …) | `/gamemodes/` |
| **Filterscript** | Kleines Zusatzskript, das parallel zum Gamemode läuft | `/filterscripts/` |
| **Plugin** | Native Erweiterung des Servers, z.B. für MySQL oder den Streamer | `/plugins/` |

> [!NOTE]
> Auf Deinem Server läuft der SA-MP-Server 0.3.7 mit der Konfigurationsdatei `server.cfg` im Hauptverzeichnis. Gamemode, Filterscripts und Plugins trägst Du am einfachsten in der Verwaltung im **Config-Editor** im Bereich **Gamemodes und Plugins** ein. Der **Config-Editor** schreibt Deine Einträge in die `server.cfg`.

> [!WARNING]
> Stoppe Deinen Server über die Verwaltung, bevor Du Dateien hochlädst oder die Konfiguration änderst.

## Gamemode installieren

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Gamemode hochladen**\
   Lade die `.amx`-Datei Deines Gamemodes in folgendes Verzeichnis hoch:

   ```text
   /gamemodes/
   ```

   > [!NOTE]
   > Auf den Server gehört immer die kompilierte `.amx`-Datei. Die zugehörige `.pwn`-Datei ist nur der Quelltext und wird vom Server nicht gestartet.

4. **Gamemode eintragen**\
   Öffne in der Verwaltung den **Config-Editor** und trage im Feld **Gamemode** den Dateinamen **ohne** die Endung `.amx` ein, gefolgt von der Anzahl der Runden, zum Beispiel:

   ```text
   mein-gamemode 1
   ```

   Die Zahl dahinter gibt an, wie viele Runden der Gamemode läuft, bevor der Server zum nächsten Eintrag wechselt. Nach der Installation steht hier `grandlarc 1`. In der `server.cfg` steht der Eintrag als `gamemode0 mein-gamemode 1`.

5. **Server starten**\
   Speichere die Änderung und starte Deinen Server.

> [!TIP]
> Möchtest Du mehrere Gamemodes im Wechsel laufen lassen, ergänzt Du in der `server.cfg` fortlaufend `gamemode1`, `gamemode2` und so weiter. Das Feld **Gamemode** im **Config-Editor** steht für den Eintrag `gamemode0`.

## Filterscript installieren

Filterscripts laufen zusätzlich zum Gamemode und lassen sich beliebig kombinieren.

1. **Filterscript hochladen**\
   Lade die `.amx`-Datei per [SFTP](/tutorials/gameserver/establish-sftp-connection) in folgendes Verzeichnis hoch:

   ```text
   /filterscripts/
   ```

2. **Filterscript eintragen**\
   Trage im **Config-Editor** in der Liste **Filterscripts** den Dateinamen ohne `.amx` ein, einen Eintrag pro Filterscript, zum Beispiel `Race_System`. Nach der Installation stehen dort `base`, `gl_actions`, `gl_property` und `gl_realtime`. In der `server.cfg` stehen alle Filterscripts durch Leerzeichen getrennt in einer Zeile:

   ```text
   filterscripts base Race_System Anticheat
   ```

3. **Server starten**\
   Speichere die Änderung und starte Deinen Server.

## Plugin installieren

> [!IMPORTANT]
> Dein Server läuft unter **Linux** und benötigt Plugins deshalb zwingend als `.so`-Datei. Windows-Plugins im `.dll`-Format funktionieren **nicht**. Viele Plugins werden für beide Systeme angeboten – achte beim Download auf die Linux-Version.

1. **Plugin hochladen**\
   Lade die `.so`-Datei per [SFTP](/tutorials/gameserver/establish-sftp-connection) in folgendes Verzeichnis hoch:

   ```text
   /plugins/
   ```

2. **Include ablegen**\
   Bringt das Plugin eine Include-Datei mit (z.B. `streamer.inc` oder `sscanf2.inc`), brauchst Du sie, um Deinen Gamemode damit zu kompilieren. Auf dem Server kannst Du sie im Ordner `/include/` ablegen.

3. **Plugin eintragen**\
   Trage im **Config-Editor** in der Liste **Plugins** den Dateinamen **mit** Endung ein, einen Eintrag pro Plugin, zum Beispiel `mysql.so`. In der `server.cfg` steht das so:

   ```text
   plugins mysql.so streamer.so
   ```

4. **Server starten**\
   Speichere die Änderung und starte Deinen Server.

## Eigene Modelle (Custom Models) einbinden

Eigene Fahrzeuge, Objekte oder Skins als `.dff`- und `.txd`-Dateien (Custom Models) gibt es erst ab SA-MP 0.3.DL. Auf Deinem Server läuft SA-MP 0.3.7, das Custom Models nicht unterstützt. Einstellungen wie `useartwork` und `artpath` haben deshalb keine Wirkung.

## Wo speichern Skripte ihre Daten?

Alles, was ein Gamemode dauerhaft speichert – Accounts, Häuser, Fahrzeuge, Statistiken – legt er selbst an. Der einzige Ordner, in den Pawn-Skripte schreiben dürfen, ist:

```text
/scriptfiles/
```

> [!NOTE]
> Skripte können nicht auf Dateien außerhalb von `scriptfiles` zugreifen. Viele größere Gamemodes speichern ihre Daten stattdessen in einer MySQL- oder SQLite-Datenbank. Wie Du diese Daten sicherst, steht unter [Backup erstellen](/tutorials/gameserver/gta-samp/create-backup).

> [!IMPORTANT]
> Singleplayer-Mods für GTA San Andreas (`.asi`-Plugins, CLEO-Skripte, ausgetauschte Modelle) sind **keine** Servermods. Sie gehören nicht auf den Server und verhindern auf dem PC Deiner Spieler sogar den Start des Multiplayer-Clients.
