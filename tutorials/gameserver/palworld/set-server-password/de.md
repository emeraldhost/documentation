---
slug: "server-passwort-setzen"
language: "de"
title: "So setzt Du ein Passwort auf Deinem Palworld Server"
description: "Passwort auf einem Palworld Server setzen"
tags: []
date: "2026-02-28"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["palworld"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server Passwort setzen"
sort: 27
related: ["gameserver/palworld/kick-ban-players", "gameserver/palworld/reset-world", "gameserver/palworld/restore-automatic-backup", "gameserver/palworld/upload-savegame"]
---

Du kannst Deinen Server mit einem Passwort schützen, sodass nur Spieler mit dem Passwort beitreten können.

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Server-Passwort finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Allgemein**. Dort findest Du das Feld **Server-Passwort**.

3. **Passwort setzen**\
   Trage das gewünschte Passwort ein. Erlaubt sind nur Buchstaben, Zahlen, `-` und `_`.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, wähle im Dialog **Änderungen speichern** unter **Beim Speichern** die Option **Neu starten** und bestätige mit **Stoppen, speichern und starten**.

> [!TIP]
> Um das Passwort zu entfernen und den Server wieder öffentlich zu machen, leere das Feld **Server-Passwort** und speichere.

> [!WARNING]
> Setze das Server-Passwort nicht direkt in der `PalWorldSettings.ini`, da es beim nächsten Serverstart von der Verwaltung überschrieben wird.
