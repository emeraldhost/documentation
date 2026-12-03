---
slug: "config-dateien-bearbeiten"
language: "de"
title: "So bearbeitest Du die Konfigurationsdateien auf Deinem SCP: Secret Laboratory Server"
description: "Konfigurationsdateien auf einem SCP: Secret Laboratory Server bearbeiten"
tags: []
date: "2026-08-24"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["scp-secret-laboratory"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Config-Dateien bearbeiten"
sort: 2
related: ["gameserver/scp-secret-laboratory/configure-friendly-fire", "gameserver/scp-secret-laboratory/create-backup", "gameserver/scp-secret-laboratory/get-server-verified", "gameserver/scp-secret-laboratory/install-exiled-plugins"]
---

Bei SCP: Secret Laboratory liegt die Server-Konfiguration in Textdateien. Die wichtigsten Einstellungen änderst Du bequem im **Config-Editor** der Verwaltung, alles Weitere direkt in den Dateien. Diese Anleitung zeigt Dir, welche Einstellungen der Config-Editor bietet, wo die Dateien liegen, welche Datei wofür zuständig ist und wie Du Änderungen sicher vornimmst.

## Einstellungen im Config-Editor

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und navigiere zum **Config-Editor**.

2. **Werte anpassen**\
   Passe die gewünschten Felder an (siehe Tabelle unten).

3. **Speichern**\
   Klicke auf **Prüfen und speichern** und wähle, ob Dein Server dabei neu gestartet werden soll.

| Feld | Bereich | Schlüssel in der `config_gameplay.txt` |
|------|---------|----------------------------------------|
| **Servername** | Allgemein | `server_name` – siehe [Servernamen ändern](/tutorials/gameserver/scp-secret-laboratory/change-server-name) |
| **Maximale Spieler** | Allgemein | `max_players` (`1` bis `100`, Standard `20`) – siehe [Maximale Spieler ändern](/tutorials/gameserver/scp-secret-laboratory/change-max-players) |
| **Titel der Spielerliste** | Allgemein | `player_list_title` |
| **Serverinfo (Pastebin-ID)** | Allgemein | `serverinfo_pastebin_id` – siehe [Server-Info hinterlegen](/tutorials/gameserver/scp-secret-laboratory/set-up-server-info) |
| **Kontakt-E-Mail** | Allgemein | `contact_email` – siehe [Server verifizieren lassen](/tutorials/gameserver/scp-secret-laboratory/get-server-verified) |
| **Friendly Fire** | Gameplay | `friendly_fire` – siehe [Friendly Fire konfigurieren](/tutorials/gameserver/scp-secret-laboratory/configure-friendly-fire) |
| **Tickrate** (Expertenmodus) | Server | `server_tickrate` (`30` bis `120`, Standard `60`) |
| **Automatische Updates** | Server | Kein Schlüssel in der Datei: eingeschaltet holt Dein Server bei jedem Start die neueste Serverversion |

Das Feld **Tickrate** siehst Du erst, wenn Du im **Config-Editor** in den **Expertenmodus** wechselst. Dort findest Du unter **Weitere Einstellungen** außerdem viele weitere Schlüssel der `config_gameplay.txt`, für die es kein eigenes Feld gibt.

Die Einträge der Whitelist und der reservierten Plätze pflegst Du per SFTP in den Dateien `UserIDWhitelist.txt` und `UserIDReservedSlots.txt` im selben Port-Ordner, siehe [Whitelist einrichten](/tutorials/gameserver/scp-secret-laboratory/set-up-whitelist) und [Reservierte Slots einrichten](/tutorials/gameserver/scp-secret-laboratory/set-up-reserved-slots).

> [!NOTE]
> Der Config-Editor arbeitet automatisch im Ordner Deines aktuellen Game Ports. Den Port-Ordner musst Du nur heraussuchen, wenn Du eine Datei per SFTP bearbeitest.

## Wo liegen die Konfigurationsdateien?

Alle Spiel-Konfigurationsdateien liegen in folgendem Verzeichnis – ersetze `<Port>` durch den Game Port Deines Servers:

```text
/.config/SCP Secret Laboratory/config/<Port>/
```

Den Game Port findest Du in der Verwaltung unter **Übersicht**.

> [!WARNING]
> Der Game Port wird automatisch zugewiesen. Unter `/.config/SCP Secret Laboratory/config/` können deshalb mehrere Port-Ordner liegen, zum Beispiel von einer früheren Port-Zuweisung. Der Server liest ausschließlich den Ordner, dessen Name dem aktuellen Game Port entspricht – Änderungen in einem alten Port-Ordner haben keine Wirkung. Prüfe deshalb vor jeder Änderung den aktuellen Game Port in der **Übersicht** der Verwaltung.

## Welche Datei wofür?

| Datei | Zweck |
|-------|-------|
| `config_gameplay.txt` | Gameplay-Einstellungen des Servers, z.B. Spielregeln und Rundenverhalten |
| `config_remoteadmin.txt` | Ränge und Rechte – siehe [Ränge vergeben](/tutorials/gameserver/scp-secret-laboratory/assign-ranks) |
| `UserIDWhitelist.txt` | Spieler auf der Whitelist – siehe [Whitelist einrichten](/tutorials/gameserver/scp-secret-laboratory/set-up-whitelist) |

> [!NOTE]
> Plugin-Konfigurationen liegen nicht in diesem Verzeichnis. EXILED speichert die Configs seiner Plugins unter `/.config/EXILED/Configs/` – mehr dazu in der Anleitung [EXILED Plugins installieren](/tutorials/gameserver/scp-secret-laboratory/install-exiled-plugins).

## Aufbau der Dateien

Einstellungen stehen im Format `schlüssel: wert`, eine Einstellung pro Zeile. Zeilen, die mit `#` beginnen, sind Kommentare und werden vom Server ignoriert:

```text
# Diese Zeile ist ein Kommentar
friendly_fire: false
```

Ändere nur den Wert hinter dem Doppelpunkt und lass den Schlüsselnamen unverändert.

## Konfigurationsdatei bearbeiten

> [!IMPORTANT]
> Stoppe Deinen Server immer, bevor Du eine Konfigurationsdatei bearbeitest. Nur so ist sichergestellt, dass der Server Deine Änderungen beim nächsten Start zuverlässig übernimmt.

1. **Game Port herausfinden**\
   Öffne die Verwaltung Deines Servers und notiere Dir den Game Port aus der **Übersicht**.

2. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

3. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

4. **Konfigurationsdatei öffnen**\
   Wechsle in folgendes Verzeichnis – ersetze `<Port>` durch Deinen Game Port – und öffne die gewünschte Datei:

   ```text
   /.config/SCP Secret Laboratory/config/<Port>/
   ```

5. **Änderungen vornehmen**\
   Passe die gewünschten Werte im Format `schlüssel: wert` an und speichere die Datei.

6. **Server starten**\
   Starte Deinen Server über die Verwaltung. Die Änderungen greifen erst mit diesem Start.

> [!NOTE]
> Der sichere Weg ist ein Neustart über die Verwaltung. Viele Änderungen kannst Du aber auch mit dem Konsolenbefehl `config reload` ohne Neustart übernehmen, manche greifen dann erst in der nächsten Runde – siehe [Konsolenbefehle nutzen](/tutorials/gameserver/scp-secret-laboratory/use-console-commands#konfiguration-ohne-neustart-neu-laden).
