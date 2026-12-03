---
slug: "backup-erstellen"
language: "de"
title: "So erstellst Du ein Backup Deines No Love Lost Servers"
description: "Backup eines No Love Lost Servers erstellen"
tags: []
date: "2026-07-31"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["no-love-lost"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Backup erstellen"
sort: 1
related: ["gameserver/no-love-lost/join-server"]
---

Ein Backup Deines No Love Lost Servers sichert die Serverdateien und die Installation. So kommst Du nach einem fehlgeschlagenen Update oder beschädigten Serverdateien schnell wieder auf einen funktionierenden Stand zurück.

## Wann solltest Du ein Backup erstellen?

- Vor Updates der Server-Version
- Vor Änderungen an den Einstellungen im **Config-Editor**
- Vor einer Neuinstallation der Serverdateien
- In regelmäßigen Abständen, damit Du jederzeit einen sicheren Stand hast

## Backup erstellen

Den genauen Ablauf zum Erstellen, Verwalten und Wiederherstellen eines Backups findest Du im allgemeinen Guide: [Backup erstellen](/tutorials/gameserver/create-backup).

> [!WARNING]
> Stoppe Deinen Server, bevor Du ein Backup erstellst oder wiederherstellst. So ist sichergestellt, dass währenddessen keine Dateien geschrieben werden und das Backup vollständig ist.

> [!NOTE]
> No Love Lost legt auf dem Server keine Konfigurationsdatei an – Servername, Server-Passwort und maximale Spieleranzahl stellst Du im **Config-Editor** ein, die Verwaltung übergibt sie bei jedem Start an den Server. Ein Backup sichert deshalb vor allem die Serverinstallation und die Spieldateien.

> [!TIP]
> Sperre wichtige Backups (z.B. vor größeren Änderungen), damit sie nicht durch automatische Backups überschrieben werden. Lade besonders wichtige Backups zusätzlich auf Deinen PC herunter, falls Dein Backup-Limit erreicht wird.

> [!NOTE]
> Seit EmeraldHost 2.0 kannst Du automatische Backups und Neustarts selbst in der Verwaltung unter **Geplante Aufgaben** einrichten, siehe [Geplante Aufgaben einrichten](/tutorials/gameserver/set-up-scheduled-tasks).
