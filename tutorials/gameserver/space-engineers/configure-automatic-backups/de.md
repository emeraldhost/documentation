---
slug: "automatische-backups-aktivieren"
language: "de"
title: "So richtest Du automatische Backups auf Deinem Space Engineers Server ein"
description: "Automatische Backups auf einem Space Engineers Server einrichten"
tags: []
date: "2026-07-08"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["space-engineers"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Automatische Backups aktivieren"
sort: 2
related: ["gameserver/space-engineers/change-server-description", "gameserver/space-engineers/change-server-name", "gameserver/space-engineers/download-world", "gameserver/space-engineers/enable-experimental-mode"]
---

Dein Server speichert die Welt in regelmäßigen Abständen automatisch und legt dabei jedes Mal ein Backup an. So legst Du fest, wie oft das passiert.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Automatisches Speichern einschalten**\
   Im Bereich **Server** muss der Schalter **Automatisch speichern** eingeschaltet sein. Das ist der Standard. Nur dann zeigt der Config-Editor das Feld **Speichern alle** an.

4. **Intervall festlegen**\
   Trage im Feld **Speichern alle** das gewünschte Intervall in Minuten ein, in dem der Server die Welt speichert (`1` bis `999`, Standard: `5`). Nach jedem erfolgreichen Speichern legt der Server ein Backup im Ordner `/config/Saves/World/Backup/` an.

5. **Server neu starten**\
   Speichere die Einstellungen und starte Deinen Server neu, damit die Änderungen übernommen werden.

> [!NOTE]
> Die Verwaltung schreibt **Automatisch speichern** und **Speichern alle** bei jedem Start als `EnableSaving` und `AutoSaveInMinutes` in die Konfiguration und in Deine Welt. Änderst Du diese Einträge direkt in einer Datei, hat das deshalb keine Wirkung. Lass **Automatisch speichern** eingeschaltet, damit Dein Server regelmäßig speichert.

Wie Du Deine Welt aus einem dieser Backups wiederherstellst und wie viele Backups Dein Server aufbewahrt, erfährst Du unter [Automatisches Backup wiederherstellen](/tutorials/gameserver/space-engineers/restore-automatic-backup).

> [!TIP]
> Ein manuelles Backup kannst Du jederzeit zusätzlich über die [Backup-Funktion](/tutorials/gameserver/create-backup) in der Verwaltung erstellen.
