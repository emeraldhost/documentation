---
slug: "welt-zuruecksetzen"
language: "de"
title: "So setzt Du die Welt Deines Enshrouded Servers zurück"
description: "Welt eines Enshrouded Servers zurücksetzen"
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
short_title: "Welt zurücksetzen"
sort: 14
related: ["gameserver/enshrouded/join-server", "gameserver/enshrouded/kick-ban-players", "gameserver/enshrouded/performance-problems-on-enshrouded-servers", "gameserver/enshrouded/read-server-log"]
---

Eine frische Welt bekommst Du in der Verwaltung auf der Seite **Welten** mit **Zurücksetzen**. Die Verwaltung löscht dabei Deine Welt, und beim nächsten Start legt der Server automatisch eine neue an.

> [!IMPORTANT]
> Beim Zurücksetzen ist Deine bisherige Welt unwiederbringlich weg: alle Basen und Gebäude, jede Veränderung am Terrain, sämtliche Truhen samt Inhalt und der komplette Fortschritt in der Welt. Auch die automatischen Sicherungen der Welt werden gelöscht. Erstelle deshalb **zuerst** ein Backup – ohne Sicherung kommst Du an Deinen alten Stand nie wieder heran.

## Welt zurücksetzen

1. **Welten öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Welten**.

2. **Zurücksetzen wählen**\
   Klicke in der Karte Deiner Welt auf **Zurücksetzen**. Es öffnet sich der Dialog **Welt zurücksetzen**.

3. **Backup erstellen**\
   Lass **Vorher Backup erstellen** eingeschaltet, damit die Verwaltung Deinen ganzen Server sichert, bevor sie die Welt löscht. Zusätzlich kannst Du den Spielstand vorher auf Deinen PC herunterladen: [Savegame herunterladen](/tutorials/gameserver/enshrouded/download-savegame).

4. **Bestätigen**\
   Wähle, ob der Server danach wieder starten soll, und bestätige. Läuft Dein Server, stoppt die Verwaltung ihn dafür kurz. Beim nächsten Start erzeugt er eine neue Welt. Sobald in der Konsole `[Session] 'HostOnline' (up)!` erscheint, kannst Du beitreten.

Mehr zur Seite **Welten** erfährst Du unter [Welten verwalten](/tutorials/gameserver/manage-worlds).

## Welt per SFTP zurücksetzen

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung. Ein laufender Server schreibt die Welt regelmäßig erneut auf die Festplatte – lösche die Dateien deshalb niemals im laufenden Betrieb.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Spielstand löschen**\
   Wechsle in den Ordner `savegame` und lösche die Weltdatei `world0.ksd`. Lösche außerdem im Unterordner `backup` die automatischen Sicherungen `world0.ksd.backup-0` bis `world0.ksd.backup-9`. Den Ordner `savegame` selbst kannst Du stehen lassen.

4. **Server starten**\
   Starte Deinen Server über die Verwaltung. Beim Hochfahren erzeugt er eine neue Welt.

> [!WARNING]
> Lösche wirklich nur die Dateien der Welt. Die Datei `enshrouded_server.json` liegt im Hauptverzeichnis und enthält Deine komplette Serverkonfiguration – löschst Du sie, sind auch Deine Rollen und Passwörter weg.

## Was weg ist und was bleibt

| Weg | Bleibt |
|-----|--------|
| Basen und Gebäude | Dein Charakter mit Level, Fähigkeiten und Rucksack |
| Veränderungen am Terrain | Die Serverkonfiguration aus der `enshrouded_server.json` |
| Truhen und ihr Inhalt | Rollen und Passwörter |
| Der gesamte Fortschritt in der Welt | Deine zuvor erstellten Backups |

> [!NOTE]
> Auf dem Server wird nur der Fortschritt der Welt gespeichert. Dein Charakter – Level, Fähigkeitspunkte und der Inhalt Deines Rucksacks – wird auf Deinem eigenen Rechner gespeichert. Du startest in der neuen Welt also mit Deinem gewohnten Charakter, aber ohne Basis und ohne Lager.

> [!TIP]
> Soll die neue Welt nach anderen Regeln laufen, ändere die [Schwierigkeit](/tutorials/gameserver/enshrouded/adjust-difficulty), bevor Du den Server wieder startest.

> [!TIP]
> **Alte Welt zurückholen**\
> Hast Du vor dem Zurücksetzen ein Backup erstellt, stellst Du es über die Verwaltung wieder her: [Backup erstellen](/tutorials/gameserver/enshrouded/create-backup). Hast Du den Spielstand stattdessen auf Deinen PC heruntergeladen, lädst Du ihn wieder hoch: [Savegame hinzufügen](/tutorials/gameserver/enshrouded/add-savegame).
