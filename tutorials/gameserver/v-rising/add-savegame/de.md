---
slug: "savegame-hinzufuegen"
language: "de"
title: "So fügst Du ein Savegame zu Deinem V Rising Server hinzu"
description: "Schritt-für-Schritt-Anleitung, wie Du ein Savegame auf Deinem V Rising-Server Hinzufügen"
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
short_title: "Savegame hinzufügen"
sort: 7
related: ["gameserver/v-rising/download-savegame", "gameserver/v-rising/install-bepinex", "gameserver/v-rising/change-game-settings", "gameserver/v-rising/change-save-interval"]
---

> [!CAUTION]
> Wenn Du ein neues Savegame hinzufügst, **wird Dein aktueller Spielstand überschrieben** und kann **nicht wiederhergestellt** werden.
> Erstelle unbedingt ein **Backup**, falls Du Dein aktuelles Savegame später erneut verwenden möchtest.

> [!NOTE]
> Ein lokales Savegame findest Du im folgenden Verzeichnis auf Deinem PC: ```C:\Users\<Benutzername>\AppData\LocalLow\Stunlock Studios\VRising\Saves```

Dein Server speichert jeden Spielstand in einem eigenen Ordner unter `save-data/Saves/v4`. Welchen Ordner er lädt, legt im **Config-Editor** im Bereich **Server und Speichern** das Feld **Name des Spielstands** fest (Standard: `world1`).

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines V Rising Servers.

2. **Server stoppen**\
   Stoppe Deinen V Rising Server.

3. **Zum Ordner navigieren**\
   Öffne den **Datei-Browser** oder verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) und navigiere zum Ordner ```save-data/Saves/v4```.

4. **Savegame-Ordner öffnen**\
   Öffne den Ordner, dessen Name im Feld **Name des Spielstands** steht.

5. **Dateien hochladen**\
   Lösche die vorhandenen Dateien und lade die neuen Dateien Deines gewünschten Savegames hoch.

6. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderungen übernommen werden.

> [!TIP]
> Möchtest Du Deinen bisherigen Spielstand behalten, lade das Savegame stattdessen in einen neuen Ordner unter `save-data/Saves/v4` hoch und trage dessen Namen im Feld **Name des Spielstands** ein. Erlaubt sind Buchstaben, Ziffern, `_`, `.` und `-`. Der alte Spielstand bleibt dann erhalten.
