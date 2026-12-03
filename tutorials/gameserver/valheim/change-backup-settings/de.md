---
slug: "backup-einstellungen-aendern"
language: "de"
title: "So änderst Du die Backup Einstellungen auf Deinem Valheim Server"
description: "Backup Einstellungen auf einem Valheim Server ändern"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["valheim"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Backup Einstellungen ändern"
sort: 8
related: ["gameserver/valheim/add-savegame", "gameserver/valheim/change-branch", "gameserver/valheim/change-server-name", "gameserver/valheim/create-backup"]
---

Du kannst einstellen, wie oft der Server Deine Welt speichert und wie viele automatische Weltbackups er anlegt.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Backup-Einstellungen anpassen**\
   Passe im Bereich **Speichern und Backups** die folgenden Felder an:

   | Feld | Beschreibung | Standard |
   |------|-------------|----------|
   | **Speichern alle** | Wie oft der Server die Welt automatisch speichert, in Sekunden (`60` bis `86400`). Das ist nicht der Abstand zwischen den Backups. | `1800` (30 Minuten) |
   | **Aufbewahrte Weltbackups** | So viele automatische Weltbackups hebt der Server auf (`0` bis `100`). Ist die Zahl erreicht, wird das älteste Backup gelöscht. | `4` |
   | **Erstes Backup nach** (Expertenmodus) | Nach so vielen Sekunden legt der Server das erste automatische Backup an | `7200` (2 Stunden) |
   | **Weitere Backups alle** (Expertenmodus) | Abstand der weiteren automatischen Backups in Sekunden | `43200` (12 Stunden) |

   Felder mit dem Zusatz (Expertenmodus) siehst Du erst, wenn Du im **Config-Editor** in den **Expertenmodus** wechselst.

4. **Server neu starten**\
   Speichere die Einstellungen und starte Deinen Server neu.

> [!NOTE]
> Die automatischen Backups legt der Server als eigene Ordner im Verzeichnis `/.config/unity3d/IronGate/Valheim/worlds_local/` direkt neben Deiner Welt ab. Wie Du eines davon zurückspielst, erfährst Du in [Automatisches Backup wiederherstellen](/tutorials/gameserver/valheim/restore-automatic-backup).
