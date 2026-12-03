---
slug: "savegame-herunterladen"
language: "de"
title: "So lädst Du das Savegame Deines Conan Exiles Servers herunter"
description: "Savegame von einem Conan Exiles Server herunterladen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["conan-exiles"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame herunterladen"
sort: 8
related: ["gameserver/conan-exiles/change-server-region", "gameserver/conan-exiles/create-backup", "gameserver/conan-exiles/enable-battleye", "gameserver/conan-exiles/enable-pvp"]
---

Du kannst das Savegame Deines Servers jederzeit auf Deinen PC herunterladen – zum Beispiel als zusätzliche Sicherung, zum Archivieren oder um es auf einen anderen Server zu übertragen. Seit Conan Exiles Enhanced besteht das Savegame aus der Datei `game_0.db` und, falls vorhanden, den zugehörigen Dateien `game_0.db-wal` und `game_0.db-shm`.

> [!WARNING]
> Stoppe Deinen Server, bevor Du die Dateien herunterlädst. Während der Server läuft, speichert er regelmäßig – Du würdest sonst einen unvollständigen oder beschädigten Spielstand herunterladen.

> [!TIP]
> Ohne SFTP geht es in der Verwaltung unter **Welten**: Dort lädst Du die Welt über **Herunterladen** auf Deinen PC.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Verzeichnis öffnen**\
   Wechsle in folgendes Verzeichnis:

   ```text
   /ConanSandbox/Saved/
   ```

4. **Datei herunterladen**\
   Lade die Datei `game_0.db` auf Deinen PC herunter, dazu `game_0.db-wal` und `game_0.db-shm`, falls sie im Ordner liegen. Sie enthalten Deine komplette Welt inklusive aller Gebäude, Charaktere und Fortschritte. Dateien wie `game_0_backup_1.db` sind ältere Sicherungskopien des Spiels und nicht der aktuelle Spielstand.

5. **Server starten**\
   Starte Deinen Server wieder.

> [!TIP]
> Die vollständige Pfadangabe zur Savegame-Datei auf dem Server lautet `/ConanSandbox/Saved/game_0.db`. Möchtest Du das heruntergeladene Savegame lokal weiterspielen, legst Du die Datei auf Deinem PC im Conan Exiles Installationsverzeichnis unter `ConanSandbox/Saved/` ab.

> [!TIP]
> **Spielstand wieder einspielen**\
> Möchtest Du den Spielstand später wieder auf einen Server übertragen, folge der Anleitung [Savegame hinzufügen](/tutorials/gameserver/conan-exiles/add-savegame).

> [!NOTE]
> **Regelmäßige Sicherungen**\
> Für automatische bzw. regelmäßige Sicherungen kannst Du auch die Backup-Funktion nutzen: [Backup erstellen](/tutorials/gameserver/conan-exiles/create-backup).
