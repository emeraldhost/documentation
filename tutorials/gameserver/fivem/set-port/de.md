---
slug: "port-einstellen"
language: "de"
title: "So stellst Du den Gameserver Port auf Deinem FiveM Server richtig ein"
description: "Gameserver Port auf einem FiveM Server richtig einstellen"
tags: []
date: "2026-04-09"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["fivem"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Port einstellen"
sort: 3
related: ["gameserver/fivem/kick-ban-players", "gameserver/fivem/set-license-key", "gameserver/fivem/set-steam-web-api-key", "gameserver/fivem/set-up-database"]
---

Den Port Deines FiveM Servers legt EmeraldHost fest. Du musst ihn weder in der `server.cfg` noch im **txAdmin Setup** selbst eintragen: Er wird bei jedem Serverstart automatisch gesetzt, mit und ohne txAdmin. Einen anderen Port kannst Du nicht einstellen.

## Wo befindet sich die server.cfg?

Je nachdem, wie Du txAdmin eingerichtet hast, kann sich die `server.cfg` an verschiedenen Stellen befinden:

| Setup | Pfad |
|-------|------|
| Ohne txAdmin | `/home/container/server.cfg` |
| txAdmin mit der vorhandenen `server.cfg` | `/home/container/server.cfg` |
| txAdmin Recipe / Deployer | `/home/container/txData/<Profilname>/server.cfg` |
| Manueller Import | Pfad, den Du beim Import angegeben hast |

Ohne txAdmin startet Dein Server immer mit der `server.cfg` im Hauptverzeichnis. Mit txAdmin nutzt er die `server.cfg` Deines txAdmin-Profils. Im **Config-Editor** bearbeitest Du mit eingeschaltetem txAdmin genau diese Datei, sobald die Einrichtung in txAdmin abgeschlossen ist.

> [!TIP]
> Du kannst die `server.cfg` auch direkt über den **CFG Editor** in der txAdmin Web-Oberfläche bearbeiten.

## Korrekten Port finden

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Port ablesen**\
   In der **Übersicht** steht in der Box **Server Informationen** unter **IP-Adresse** die Adresse Deines Servers samt Port (`IP:Port`).

> [!NOTE]
> Der Port der txAdmin Web-Oberfläche ist ein anderer. Du findest ihn im **Config-Editor** im **Expertenmodus** unter **txAdmin-Port**, siehe [txAdmin aktivieren](/tutorials/gameserver/fivem/enable-txadmin).

## Port in der server.cfg setzen

Das musst Du nicht selbst tun:

- **Ohne txAdmin** schreibt die Verwaltung die Zeilen `endpoint_add_tcp` und `endpoint_add_udp` der `server.cfg` im Hauptverzeichnis bei jedem Start mit dem Port Deines Servers neu.
- **Mit txAdmin** setzt txAdmin den Port Deines Servers beim Start selbst. Im **Config-Editor** sind diese beiden Zeilen in der `server.cfg` Deines txAdmin-Profils deshalb gesperrt.

> [!WARNING]
> Änderst Du `endpoint_add_tcp` oder `endpoint_add_udp` in der `server.cfg` im Hauptverzeichnis von Hand, ist Deine Änderung beim nächsten Start wieder überschrieben.
