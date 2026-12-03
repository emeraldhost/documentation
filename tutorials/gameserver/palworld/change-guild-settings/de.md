---
slug: "gilden-einstellungen-aendern"
language: "de"
title: "So änderst Du die Gilden-Einstellungen auf Deinem Palworld Server"
description: "Gilden-Einstellungen auf einem Palworld Server ändern"
tags: []
date: "2026-02-28"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["palworld"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Gilden-Einstellungen ändern"
sort: 11
related: ["gameserver/palworld/change-egg-hatching-time", "gameserver/palworld/change-equipment-durability", "gameserver/palworld/change-hp-regeneration", "gameserver/palworld/change-max-dropped-items"]
---

Du kannst die maximale Anzahl an Gilden-Mitgliedern, Basen und Arbeitern anpassen.

## Gilden-Einstellungen im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellungen finden**\
   **Mitglieder pro Gilde** findest Du links unter **Einstellungen** in der Kategorie **Spieler und Gilden**, **Basen pro Gilde** und **Arbeiter pro Basis** in der Kategorie **Welt und Basen**. Alternativ suchst Du oben im Suchfeld nach dem Namen der Einstellung.

3. **Werte ändern**\
   Trage die gewünschten Werte ein:

   | Einstellung | Erlaubt | Standard |
   |-------------|---------|----------|
   | **Mitglieder pro Gilde** | `1` bis `100` | `20` |
   | **Basen pro Gilde** | `1` bis `10` | `4` |
   | **Arbeiter pro Basis** | `1` bis `50` | `15` |

   Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## Gilden-Einstellungen per SFTP ändern

> [!WARNING]
> Stelle sicher, dass Dein Server gestoppt ist, bevor Du die Config-Datei bearbeitest. Änderungen an der `PalWorldSettings.ini` werden sonst vom Spiel überschrieben.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Config-Datei öffnen**\
   Öffne die Datei `PalWorldSettings.ini` unter:

   ```text
   /Pal/Saved/Config/LinuxServer/PalWorldSettings.ini
   ```

4. **Gilden-Einstellungen anpassen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin die folgenden Einträge und ändere nur die Werte:

   ```text
   GuildPlayerMaxNum=20
   BaseCampMaxNumInGuild=4
   BaseCampWorkerMaxNum=15
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

## Alle Parameter

| Einstellung im Config-Editor | Eintrag in der Datei | Standard | Beschreibung |
|------------------------------|----------------------|----------|-------------|
| **Mitglieder pro Gilde** | `GuildPlayerMaxNum` | `20` | Maximale Spieler pro Gilde |
| **Basen pro Gilde** | `BaseCampMaxNumInGuild` | `4` | Maximale Basen pro Gilde |
| **Arbeiter pro Basis** | `BaseCampWorkerMaxNum` | `15` | Maximale Arbeiter pro Basis |
| **Inaktive Gilden auflösen** | `bAutoResetGuildNoOnlinePlayers` | aus | Löst Gilden auf, deren Mitglieder lange nicht online waren |
| **Gilden auflösen nach** | `AutoResetGuildTimeNoOnlinePlayers` | `72` | Stunden ohne ein Mitglied online, bis eine Gilde aufgelöst wird (`1` bis `720`). Wirkt nur, wenn **Inaktive Gilden auflösen** an ist. |

> [!WARNING]
> Hohe Werte bei **Arbeiter pro Basis** (`BaseCampWorkerMaxNum`) können die Performance des Servers beeinträchtigen.
