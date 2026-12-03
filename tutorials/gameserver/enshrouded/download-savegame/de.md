---
slug: "savegame-herunterladen"
language: "de"
title: "So lädst Du das Savegame Deines Enshrouded Servers herunter"
description: "Savegame von einem Enshrouded Server herunterladen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame herunterladen"
sort: 5
related: ["gameserver/enshrouded/control-automatic-updates", "gameserver/enshrouded/create-backup", "gameserver/enshrouded/enable-text-chat", "gameserver/enshrouded/enable-voice-chat"]
---

Du kannst den Spielstand Deines Servers jederzeit auf Deinen PC herunterladen – zum Beispiel als zusätzliche Sicherung, zum Archivieren oder um ihn auf einen anderen Server zu übertragen. Die Welt Deines Servers ist die Datei `world0.ksd` im Ordner `savegame`.

## Spielstand in der Verwaltung herunterladen

1. **Welten öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Welten**.

2. **Herunterladen wählen**\
   Klicke in der Karte Deiner Welt auf **Herunterladen**.

3. **Sicherungen mitnehmen (optional)**\
   Ohne weitere Auswahl lädst Du die Welt als einzelne Datei herunter. Schaltest Du **Sicherungen mitnehmen** ein, packt die Verwaltung zusätzlich die automatischen Sicherungen aus dem Ordner `savegame/backup` mit in ein Archiv.

4. **Herunterladen**\
   Folge den Schritten im Dialog. Läuft Dein Server, zeigt Dir der Dialog, ob die Verwaltung ihn für eine vollständige Kopie kurz stoppt oder ob im Download der Stand der letzten Speicherung steckt.

Mehr zur Seite **Welten** erfährst Du unter [Welten verwalten](/tutorials/gameserver/manage-worlds).

## Spielstand per SFTP herunterladen

> [!WARNING]
> Stoppe Deinen Server, bevor Du die Datei herunterlädst. Während der Server läuft, speichert er regelmäßig – Du würdest sonst einen unvollständigen oder beschädigten Spielstand herunterladen.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Verzeichnis öffnen**\
   Wechsle in den Ordner `savegame`.

4. **Datei herunterladen**\
   Lade die Datei `world0.ksd` auf Deinen PC herunter. Im Unterordner `backup` liegen außerdem die letzten 10 automatischen Stände als `world0.ksd.backup-0` bis `world0.ksd.backup-9`.

5. **Server starten**\
   Starte Deinen Server wieder.

> [!TIP]
> **Spielstand wieder einspielen**\
> Möchtest Du den Spielstand später wieder auf einen Server übertragen, folge der Anleitung [Savegame hinzufügen](/tutorials/gameserver/enshrouded/add-savegame).

> [!NOTE]
> **Regelmäßige Sicherungen**\
> Für automatische bzw. regelmäßige Sicherungen kannst Du auch die Backup-Funktion nutzen: [Backup erstellen](/tutorials/gameserver/enshrouded/create-backup).
