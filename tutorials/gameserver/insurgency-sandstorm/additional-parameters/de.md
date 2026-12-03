---
slug: "zusaetzliche-parameter"
language: "de"
title: "So setzt Du zusätzliche Parameter auf Deinem Insurgency: Sandstorm Server"
description: "Zusätzliche Startparameter auf einem Insurgency: Sandstorm Server setzen"
tags: []
date: "2026-06-23"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["insurgency-sandstorm"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Zusätzliche Parameter"
sort: 23
related: ["gameserver/insurgency-sandstorm/add-mods", "gameserver/insurgency-sandstorm/add-mutators", "gameserver/insurgency-sandstorm/change-gamemode-settings", "gameserver/insurgency-sandstorm/change-map"]
---

Über das Feld **Zusätzliche Startparameter** kannst Du dem Server beim Start weitere Optionen mitgeben – zum Beispiel zum Aktivieren von Mods, einer Admin-Liste oder einer Map-Rotation. Das Feld ist leer, solange Du nichts einträgst. Servername, Server-Passwort, maximale Spieleranzahl, Startkarte, Szenario, Tokens und RCON-Passwort haben im **Config-Editor** eigene Felder: Trage sie dort ein und nicht als Startparameter.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Parameter eintragen**\
   Wechsle in den **Expertenmodus**, trage die gewünschten Parameter in der Gruppe **Server und Mods** im Feld **Zusätzliche Startparameter** ein und speichere die Einstellung. Mehrere Parameter trennst Du mit einem Leerzeichen. Falsche Einträge können den Start Deines Servers verhindern.

4. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderung übernommen wird.

## Häufig verwendete Parameter

| Parameter | Beschreibung |
|-----------|--------------|
| `-Mods` | Aktiviert das Mod-System (mod.io) – siehe [Mods hinzufügen](/tutorials/gameserver/insurgency-sandstorm/add-mods) |
| `-ModDownloadTravelTo=<Map>?Scenario=<Szenario>` | Lädt die Mods herunter und wechselt anschließend auf die angegebene (modifizierte) Map |
| `-Mutators=<Name1,Name2>` | Aktiviert Mutatoren (z.B. von manchen Mods benötigt) |
| `-AdminList=Admins` | Lädt die Admin-Liste `Admins.txt` – siehe [Admins hinzufügen](/tutorials/gameserver/insurgency-sandstorm/add-admins) |
| `-MapCycle=<Datei>` | Verwendet die angegebene Map-Rotations-Datei (ohne Dateiendung) – siehe [Map Cycle einrichten](/tutorials/gameserver/insurgency-sandstorm/set-map-cycle) |

> [!NOTE]
> Eine vollständige Übersicht aller verfügbaren Parameter findest Du im offiziellen [Server Admin Guide](https://mod.io/g/insurgencysandstorm/r/server-admin-guide).
