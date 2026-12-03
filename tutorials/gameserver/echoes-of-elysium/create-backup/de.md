---
slug: "backup-erstellen"
language: "de"
title: "So erstellst Du ein Backup Deines Echoes of Elysium Servers"
description: "Backup eines Echoes of Elysium Servers erstellen"
tags: []
date: "2026-07-31"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["echoes-of-elysium"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Backup erstellen"
sort: 1
related: ["gameserver/echoes-of-elysium/add-savegame", "gameserver/echoes-of-elysium/download-savegame", "gameserver/echoes-of-elysium/join-server"]
---

Ein regelmäßiges Backup Deines Echoes of Elysium Servers schützt Dich vor Datenverlust – egal ob durch ein fehlgeschlagenes Update, eine fehlerhafte Konfiguration oder einen versehentlich überschriebenen Spielstand.

## Wann solltest Du ein Backup erstellen?

- Vor Updates der Server-Version
- Vor größeren Änderungen an der Konfiguration
- Vor dem Hochladen eines anderen Spielstands
- Vor einem Umzug auf einen anderen Server
- In regelmäßigen Abständen, damit Du jederzeit einen sicheren Stand hast

## Backup erstellen

Den genauen Ablauf zum Erstellen, Verwalten und Wiederherstellen eines Backups findest Du im allgemeinen Guide: [Backup erstellen](/tutorials/gameserver/create-backup).

> [!WARNING]
> Stoppe Deinen Server, bevor Du ein Backup erstellst oder wiederherstellst. Im laufenden Betrieb schreibt der Server regelmäßig in die Weltdaten – eine Sicherung während des Betriebs kann unvollständig sein.

> [!TIP]
> Sperre wichtige Backups (z.B. vor großen Änderungen), damit sie nicht durch automatische Backups überschrieben werden. Lade besonders wichtige Backups zusätzlich auf Deinen PC herunter, falls Dein Backup-Limit erreicht wird.

> [!NOTE]
> Möchtest Du nur die Welt sichern, kannst Du sie auch einzeln herunterladen: [Savegame herunterladen](/tutorials/gameserver/echoes-of-elysium/download-savegame). Der komplette Spielstand liegt im Verzeichnis `world`.

## Serverseitige Sicherungen

Echoes of Elysium legt zusätzlich bei jedem Speichern selbst eine Sicherung der Welt an. Die Sicherungen landen als `WorldSave-*.zip` im Ordner `Saves` innerhalb Deiner Welt unter `world/`. In der **Verwaltung** findest Du im **Config-Editor** im Bereich **Speichern und Backups** folgende Felder dafür:

| Feld | Bedeutung |
|------|-----------|
| **Speichern alle** | Abstand in Minuten, in dem der Server die laufende Welt speichert und dabei eine Sicherung anlegt (`1` bis `1440`, Standard: `5`). |
| **Anzahl der Backups begrenzen** | Schalter: eingeschaltet behält der Server nur die neuesten Sicherungen, ausgeschaltet behält das Spiel 15 Sicherungen. |
| **Aufbewahrte Backups** | Wie viele Sicherungen der Server behält, ältere löscht er (`1` bis `100`, Standard: `5`). Das Feld erscheint erst, wenn **Anzahl der Backups begrenzen** eingeschaltet ist. |

Nach einer Änderung startest Du Deinen Server neu, damit die neuen Werte übernommen werden.

> [!IMPORTANT]
> Diese serverseitigen Sicherungen liegen auf demselben Server wie Deine Welt. Sie ersetzen kein vollständiges Backup über die Verwaltung – nutze für wichtige Stände immer zusätzlich die Backup-Funktion und lade sie auf Deinen PC herunter.

> [!NOTE]
> Einen eigenen Abstand für die Sicherungen gibt es nicht: Der Server sichert bei jedem Speichern, also im Abstand aus **Speichern alle**. **Anzahl der Backups begrenzen** ist standardmäßig ausgeschaltet.

> [!NOTE]
> Seit EmeraldHost 2.0 kannst Du automatische Backups und Neustarts selbst in der Verwaltung unter **Geplante Aufgaben** einrichten, siehe [Geplante Aufgaben einrichten](/tutorials/gameserver/set-up-scheduled-tasks).
