---
slug: "spieler-kicken-bannen"
language: "de"
title: "So kickst und bannst Du Spieler auf Deinem VEIN Server"
description: "Spieler auf einem VEIN Server kicken und bannen"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["vein"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spieler kicken & bannen"
sort: 6
related: ["gameserver/vein/create-backup", "gameserver/vein/download-savegame", "gameserver/vein/enable-whitelist", "gameserver/vein/join-server"]
---

Du kannst Spieler über die `Game.ini` dauerhaft vom Server ausschließen.

## Spieler bannen

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Game.ini öffnen**\
   Öffne die Datei `Game.ini` und suche den Abschnitt:

   ```text
   [/Script/Vein.VeinGameStateBase]
   ```

4. **BannedPlayers hinzufügen**\
   Füge für den ersten gebannten Spieler folgende Zeile hinzu:

   ```text
   BannedPlayers=<SteamID64>
   ```

   Jeden weiteren Spieler schreibst Du in eine neue Zeile mit einem `+` am Anfang. Ohne das `+` zählt nur die letzte Zeile:

   ```text
   [/Script/Vein.VeinGameStateBase]
   BannedPlayers=76561198000000001
   +BannedPlayers=76561198000000002
   ```

5. **Server starten**\
   Starte Deinen Server.

> [!TIP]
> Hier findest Du eine Anleitung, wie Du Deine [SteamID64](/tutorials/gameserver/steamid64-find-out) herausfindest.

## Spieler entbannen

Stoppe Deinen Server, entferne die entsprechende Zeile mit der SteamID64 aus der `Game.ini` und starte den Server wieder.
