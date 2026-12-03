---
slug: "savegame-herunterladen"
language: "de"
title: "So lädst Du das Savegame Deines Aloft Servers herunter"
description: "Savegame von einem Aloft Server herunterladen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["aloft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame herunterladen"
sort: 6
related: ["gameserver/aloft/change-server-name", "gameserver/aloft/create-backup", "gameserver/aloft/join-server", "gameserver/aloft/kick-ban-players"]
---

Du kannst den Spielstand Deines Servers jederzeit auf Deinen PC herunterladen – zum Beispiel als zusätzliche Sicherung, zum Archivieren oder um ihn auf einen anderen Server zu übertragen.

> [!WARNING]
> Stoppe Deinen Server, bevor Du die Dateien herunterlädst. Während der Server läuft, speichert er regelmäßig – Du würdest sonst einen unvollständigen oder beschädigten Spielstand herunterladen.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Verzeichnis öffnen**\
   Wechsle in folgendes Verzeichnis. Liegen dort mehrere Ordner `Data` mit einer Nummer, nimm den mit der höchsten Nummer:

   ```text
   /.wine/drive_c/users/container/AppData/LocalLow/Astrolabe Interactive/Aloft/Data06/Saves/
   ```

4. **Dateien herunterladen**\
   Lade den Ordner `w_Aloft` vollständig auf Deinen PC herunter. Das ist die Welt Deines Servers. Am sichersten ist es, den kompletten Ordner zu übertragen, damit Dir kein Teil des Spielstands fehlt.

5. **Server starten**\
   Starte Deinen Server wieder.

> [!TIP]
> **Spielstand wieder einspielen**\
> Möchtest Du den Spielstand später wieder auf einen Server übertragen, folge der Anleitung [Savegame hinzufügen](/tutorials/gameserver/aloft/add-savegame).

> [!NOTE]
> **Regelmäßige Sicherungen**\
> Für automatische bzw. regelmäßige Sicherungen kannst Du auch die Backup-Funktion nutzen: [Backup erstellen](/tutorials/gameserver/aloft/create-backup).
