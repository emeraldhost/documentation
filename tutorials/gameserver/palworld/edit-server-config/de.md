---
slug: "server-config-anpassen"
language: "de"
title: "So passt Du die Config Deines Palworld Servers an"
description: "Config eines Palworld Servers anpassen"
tags: []
date: "2026-01-06"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["palworld"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server Config anpassen"
sort: 25
related: ["gameserver/palworld/disable-death-penalty", "gameserver/palworld/download-savegame", "gameserver/palworld/enable-fast-travel", "gameserver/palworld/enable-hardcore-mode"]
---

Die Einstellungen Deines Palworld Servers stehen in der Datei `PalWorldSettings.ini`. Die meisten davon änderst Du am einfachsten im **Config-Editor** der Verwaltung, ohne die Datei selbst zu bearbeiten.

## Einstellungen im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellung finden**\
   Links unter **Einstellungen** sind die Einstellungen in die Kategorien **Allgemein**, **Spielraten**, **Gameplay**, **Spieler und Gilden**, **Welt und Basen**, **Netzwerk und Leistung** und **Server** sortiert. Alternativ suchst Du oben im Suchfeld nach dem Namen, z.B. „Erfahrung“, im **Expertenmodus** auch nach dem Schlüssel aus der Datei, z.B. `ExpRate`.

3. **Wert ändern**\
   Ändere die gewünschten Einstellungen. Manche Einstellungen siehst Du erst im **Expertenmodus**. Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. Für Änderungen an der `PalWorldSettings.ini` ist **Ohne Neustart** nicht möglich, weil der Server die Datei beim Stoppen überschreibt.

Mehr zu Modi, Suche und Speichern findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

> [!IMPORTANT]
> Lass die Einstellung **Schwierigkeit** (Expertenmodus, Kategorie **Allgemein**) auf **Keine**. Mit einer anderen Stufe ignoriert der Server alle eigenen Raten und Einstellungen.

## Was die Verwaltung bei jedem Start überschreibt

Bei **jedem** Serverstart schreibt die Verwaltung einige Einträge der `PalWorldSettings.ini` neu. Änderst Du sie direkt in der Datei, hat das keine Wirkung:

| Eintrag in der Datei | So änderst Du ihn |
|----------------------|-------------------|
| `ServerName`, `ServerDescription` | **Servername** und **Serverbeschreibung** im **Config-Editor** |
| `ServerPassword`, `AdminPassword` | **Server-Passwort** und **Admin-Passwort** im **Config-Editor** |
| `ServerPlayerMaxNum` | **Maximale Spieler** im **Config-Editor** (höchstens 32) |
| `bEnableInvaderEnemy` | **Überfälle auf Basen** im **Config-Editor** |
| `bEnableNonLoginPenalty` | **Nachteile bei Abwesenheit** im **Config-Editor** |
| `DropItemAliveMaxHours` | **Liegende Gegenstände verschwinden nach** im **Config-Editor** |
| `PublicIP`, `PublicPort`, `RCONEnabled`, `RCONPort`, `RESTAPIEnabled`, `RESTAPIPort` | Legt EmeraldHost fest, nicht änderbar |

## Config-Datei per SFTP bearbeiten

Alle übrigen Einträge kannst Du auch selbst in der Datei ändern.

> [!WARNING]
> Stoppe Deinen Server bevor Du die Config-Datei bearbeitest, da Deine Änderungen sonst vom Spiel überschrieben werden.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Config-Datei öffnen**\
   Navigiere zum folgenden Pfad und öffne die Datei `PalWorldSettings.ini`:

   ```text
   /Pal/Saved/Config/LinuxServer/PalWorldSettings.ini
   ```

4. **Einstellungen anpassen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`, getrennt durch Kommas. Ändere nur die Werte hinter dem `=` und lass Klammern, Kommas und Anführungszeichen stehen. Speichere danach die Datei.

5. **Server starten**\
   Starte Deinen Server neu, damit die Änderungen übernommen werden.
