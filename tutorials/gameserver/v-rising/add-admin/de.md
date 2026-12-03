---
slug: "admin-hinzufuegen"
language: "de"
title: "So fügst Du einen Admin auf Deinem V Rising Server hinzu"
description: "Schritt-für-Schritt-Anleitung, wie Du Admins auf Deinem V Rising-Server Hinzufügst"
tags: []
date: "2025-11-04"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["v-rising"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin hinzufügen"
sort: 1
related: ["gameserver/v-rising/add-mods", "gameserver/v-rising/download-savegame", "gameserver/v-rising/install-bepinex", "gameserver/v-rising/add-savegame"]
---

Die Admins Deines V Rising Servers stehen in der Datei `adminlist.txt` im Ordner `save-data/Settings`, eine SteamID64 pro Zeile. Am einfachsten bearbeitest Du die Liste im **Config-Editor**.

> [!TIP]
> Hier findest Du eine Anleitung, wie Du Deine [SteamID64](/tutorials/gameserver/steamid64-find-out) herausfindest.

## Admin im Config-Editor eintragen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines V Rising Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **SteamID64 eintragen**\
   Trage im Bereich **Spielerlisten** in der Liste **Admins** die SteamID64 des Spielers ein. Für mehrere Admins trägst Du jede SteamID64 als eigenen Eintrag ein.

4. **Server neu starten**\
   Speichere die Änderung und starte Deinen Server neu, damit sie übernommen wird.

> [!NOTE]
> Zeigt Dir der **Config-Editor** statt der Liste einen Hinweis auf die Spielerseite, pflegst Du die Admins in der Verwaltung unter **Spieler**.

## Admin über die Datei eintragen

1. **Datei öffnen**\
   Öffne in der Verwaltung den **Datei-Browser** oder verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server und öffne die Datei `save-data/Settings/adminlist.txt`.

2. **SteamID64 eintragen**\
   Füge die SteamID64 in einer neuen Zeile ein. Für mehrere Admins schreibst Du jede SteamID64 in eine eigene Zeile.

3. **Server neu starten**\
   Speichere die Datei und starte Deinen Server neu, damit die Änderung übernommen wird.

## Im Spiel als Admin anmelden

Der Eintrag in der Adminliste schaltet die Admin-Befehle noch nicht frei. Öffne im Spiel die Konsole und melde Dich mit diesem Befehl als Admin an:

```text
adminauth
```

Danach kannst Du Admin-Befehle wie `kick` oder `banuser` nutzen, siehe [Spieler kicken und bannen](/tutorials/gameserver/v-rising/kick-ban-players).
