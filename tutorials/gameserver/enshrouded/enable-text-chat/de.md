---
slug: "text-chat-aktivieren"
language: "de"
title: "So aktivierst Du den Text-Chat auf Deinem Enshrouded Server"
description: "Text Chat auf einem Enshrouded Server aktivieren"
tags: []
date: "2026-08-13"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Text-Chat aktivieren"
sort: 12
related: ["gameserver/enshrouded/create-backup", "gameserver/enshrouded/download-savegame", "gameserver/enshrouded/enable-voice-chat", "gameserver/enshrouded/join-server"]
---

Enshrouded bringt einen eigenen Text-Chat mit. Auf Deinem Server ist er nach der Installation **ausgeschaltet**. Du schaltest ihn in der Verwaltung im **Config-Editor** ein.

## Text-Chat aktivieren

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Text-Chat einschalten**\
   Schalte in der Kategorie **Allgemein** den Schalter **Textchat** ein.

4. **Speichern**\
   Speichere die Einstellung. Enshrouded schreibt die `enshrouded_server.json` beim Beenden selbst neu, deshalb stoppt der Config-Editor einen laufenden Server zum Speichern. Nach dem nächsten Start ist der Text-Chat aktiv.

## Mögliche Werte

| Schalter **Textchat** | Wert in der Datei | Beschreibung |
|------|------|-------------|
| ein | `true` | Text-Chat ist aktiv |
| aus | `false` | Text-Chat ist komplett deaktiviert (Standard) |

Der Schalter schreibt den Schlüssel `enableTextChat` auf der obersten Ebene der Datei `enshrouded_server.json`. Die Verwaltung überschreibt bei jedem Start nur `name`, `slotCount`, `queryPort` und `gameSettingsPreset`. Deine Text-Chat-Einstellung bleibt also dauerhaft erhalten.

> [!WARNING]
> Bearbeitest Du die `enshrouded_server.json` lieber per [SFTP](/tutorials/gameserver/establish-sftp-connection), stoppe Deinen Server vorher. Ein laufender Server überschreibt Deine Änderungen beim Beenden. Prüfe die Datei danach mit einem JSON-Formatter wie [JSONLint](https://jsonlint.com/) – ein einzelnes fehlendes Komma kann dazu führen, dass der Server Deine Einstellungen verwirft.

## Im Spiel

Ist der Text-Chat aktiv, findest Du den Chatverlauf auf der Seite **Social** im Menü. Spieler können dort einzelne Mitspieler auswählen und deren Nachrichten stummschalten.

Den Sprach-Chat schaltest Du mit eigenen Einstellungen ein. Wie das geht, liest Du unter [Voice Chat aktivieren](/tutorials/gameserver/enshrouded/enable-voice-chat).
