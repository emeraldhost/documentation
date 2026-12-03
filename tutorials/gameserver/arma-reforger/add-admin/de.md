---
slug: "admin-hinzufuegen"
language: "de"
title: "So fügst Du einen Admin auf Deinem Arma Reforger Server hinzu"
description: "Einen weiteren Admin auf einem Arma Reforger Server hinzufügen"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["arma-reforger"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin hinzufügen"
sort: 1
related: ["gameserver/arma-reforger/add-mods", "gameserver/arma-reforger/add-savegame", "gameserver/arma-reforger/become-admin", "gameserver/arma-reforger/download-savegame"]
---

Du kannst weitere Spieler dauerhaft als Admin hinzufügen. Das machst Du in der Verwaltung im **Config-Editor** in der Liste **Admins ohne Passwort**. Die Liste schreibt den Eintrag `admins` im Bereich `game` der `config.json`.

Eingetragen wird die IdentityId oder die SteamID64 des Spielers. Die IdentityId zeigt Dir der Chat-Befehl `#id` im Spiel und das Server-Log. Spielt der Spieler über Steam, funktioniert auch die SteamID64.

> [!TIP]
> Hier findest Du eine Anleitung, wie Du Deine [SteamID64](/tutorials/gameserver/steamid64-find-out) herausfindest.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor** und wechsle in den Bereich **Spieler und Rechte**.

3. **Admin eintragen**\
   Trage in der Liste **Admins ohne Passwort** die IdentityId oder die SteamID64 des Spielers ein und klicke auf **Hinzufügen**. Für mehrere Admins wiederholst Du diesen Schritt. Die Liste kann maximal 20 Einträge enthalten.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!NOTE]
> Die Liste wird erst nach einem Serverneustart wirksam. Die hier eingetragenen Spieler erhalten dauerhaft Admin-Rechte und brauchen dafür kein Admin-Passwort.

## Aufbau des Eintrags

In der `config.json` sieht die Liste so aus:

```json
"game": {
  "admins": [
    "76561198012345678",
    "76561198087654321"
  ]
}
```

Bearbeitest Du die `config.json` selbst per [SFTP](/tutorials/gameserver/establish-sftp-connection), stoppe vorher Deinen Server, trenne die Einträge durch Kommas und setze jede ID in Anführungszeichen.
