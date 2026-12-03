---
slug: "invite-code-setzen"
language: "de"
title: "So setzt Du den Invite Code auf Deinem Windrose Server"
description: "Invite Code auf einem Windrose Server setzen"
tags: []
date: "2026-04-14"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["windrose"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Invite Code setzen"
sort: 3
related: ["gameserver/windrose/enable-direct-connection", "gameserver/windrose/join-server", "gameserver/windrose/set-island-id", "gameserver/windrose/set-note"]
---

Der Invite Code wird von Spielern benötigt, um Deinen Server im Spiel zu finden. Einen eigenen Code legst Du in der Verwaltung im **Config-Editor** fest.

> [!NOTE]
> Der Invite Code muss mindestens 6 Zeichen lang sein, darf höchstens 32 Zeichen haben und nur die Zeichen `0-9`, `a-z` und `A-Z` enthalten. Er unterscheidet zwischen Groß- und Kleinschreibung. Wenn Du keinen eigenen Code festlegst, erzeugt der Server beim Start selbst einen und behält ihn auch bei späteren Starts.

## Über die Verwaltung

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Invite Code setzen**\
   Trage im Bereich **Verbindung** den gewünschten Code im Feld **Einladungscode** ein und speichere die Einstellung. Lässt Du das Feld leer, verwendet der Server seinen automatisch erzeugten Code.

4. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderung übernommen wird.

## Über die Config-Datei

In der Datei `/R5/ServerDescription.json` steht der Code im Eintrag `InviteCode`. Die Verwaltung schreibt diesen Eintrag bei jedem Start aus dem Feld **Einladungscode** neu. Änderst Du den Code direkt in der Datei, wird er beim nächsten Start überschrieben. Ändere den Code deshalb immer im **Config-Editor**.

> [!TIP]
> Hast Du keinen eigenen Code festgelegt, findest Du den automatisch erzeugten Code nach dem ersten Start im Eintrag `InviteCode` der Datei `/R5/ServerDescription.json`. Öffne sie dazu per [SFTP](/tutorials/gameserver/establish-sftp-connection) oder im **Datei-Browser** der Verwaltung.
