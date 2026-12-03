---
slug: "spieler-kicken-bannen"
language: "de"
title: "So kickst und bannst Du Spieler auf Deinem BeamMP Server"
description: "Spieler auf einem BeamMP Server kicken und bannen"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["beammp"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spieler kicken & bannen"
sort: 16
related: ["gameserver/beammp/enable-chat-logging", "gameserver/beammp/enable-private-mode", "gameserver/beammp/join-server", "gameserver/beammp/set-auth-key"]
---

Spieler kickst Du über die Serverkonsole. Einen Befehl zum Bannen hat der BeamMP Server selbst nicht: Bans verwaltest Du über ein serverseitiges Lua-Plugin.

## Spieler über die Serverkonsole kicken oder bannen

1. **Serverkonsole öffnen**\
   Öffne die Konsole Deines Servers über die Verwaltung.

2. **Spieler kicken**\
   Verwende folgenden Befehl, optional mit einem Grund:

   ```text
   kick <Name> <Grund>
   ```

> [!NOTE]
> Ein gekickter Spieler kann dem Server sofort wieder beitreten. Um Spieler dauerhaft auszuschließen, installiere ein Lua-Plugin mit Ban-Funktion, siehe [Admin hinzufügen](/tutorials/gameserver/beammp/add-admin). Die Befehle dafür hängen vom jeweiligen Plugin ab.

## Befehle im Überblick

| Befehl | Beschreibung |
|--------|-------------|
| `kick <Name>` | Spieler vom Server kicken |
| `kick <Name> <Grund>` | Spieler mit Angabe eines Grundes kicken |
