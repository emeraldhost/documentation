---
slug: "voice-chat-aktivieren"
language: "de"
title: "So aktivierst Du den Voice Chat auf Deinem Enshrouded Server"
description: "Voice Chat auf einem Enshrouded Server aktivieren"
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
short_title: "Voice-Chat aktivieren"
sort: 13
related: ["gameserver/enshrouded/download-savegame", "gameserver/enshrouded/enable-text-chat", "gameserver/enshrouded/join-server", "gameserver/enshrouded/kick-ban-players"]
---

Enshrouded bringt einen eigenen Sprach-Chat mit. Auf Deinem Server ist er nach der Installation **ausgeschaltet**. Du schaltest ihn in der Verwaltung im **Config-Editor** ein und legst dort auch fest, ob sich Spieler nur in der Nähe oder serverweit hören.

## Voice Chat aktivieren

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Voice Chat einschalten**\
   Schalte in der Kategorie **Allgemein** den Schalter **Sprachchat** ein. Danach erscheint das Feld **Sprachchat-Modus**, in dem Du den gewünschten Modus wählst.

4. **Speichern**\
   Speichere die Einstellungen. Enshrouded schreibt die `enshrouded_server.json` beim Beenden selbst neu, deshalb stoppt der Config-Editor einen laufenden Server zum Speichern. Nach dem nächsten Start ist der Voice Chat aktiv.

## Voice-Chat-Modi

| Auswahl **Sprachchat-Modus** | Wert in der Datei | Beschreibung |
|------|------|-------------|
| **In der Nähe** | `Proximity` | Nur Spieler in Deiner Nähe hören Dich (Standard) |
| **Global** | `Global` | Alle Spieler auf dem Server hören Dich |

Die Einstellungen stehen als `enableVoiceChat` und `voiceChatMode` auf der obersten Ebene der Datei `enshrouded_server.json`. Die Verwaltung überschreibt bei jedem Start nur `name`, `slotCount`, `queryPort` und `gameSettingsPreset`. Deine Voice-Chat-Einstellungen bleiben also dauerhaft erhalten.

> [!WARNING]
> Bearbeitest Du die `enshrouded_server.json` lieber per [SFTP](/tutorials/gameserver/establish-sftp-connection), stoppe Deinen Server vorher. Ein laufender Server überschreibt Deine Änderungen beim Beenden. Prüfe die Datei danach mit einem JSON-Formatter wie [JSONLint](https://jsonlint.com/) – ein einzelnes fehlendes Komma kann dazu führen, dass der Server Deine Einstellungen verwirft.

## Im Spiel

Ist der Voice Chat aktiv, können Spieler ihr Mikrofon stummschalten, zwischen Push-to-Talk und offenem Mikrofon wählen und die Eingangslautstärke anpassen. Über die Seite **Social** im Menü lassen sich außerdem einzelne Mitspieler leiser stellen oder stummschalten.

Im selben Zug kannst Du im **Config-Editor** auch Dein [Server Passwort ändern](/tutorials/gameserver/enshrouded/change-server-password) oder den [Text-Chat aktivieren](/tutorials/gameserver/enshrouded/enable-text-chat).
