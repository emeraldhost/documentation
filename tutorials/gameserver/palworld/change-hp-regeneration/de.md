---
slug: "hp-regeneration-aendern"
language: "de"
title: "So änderst Du die HP-Regeneration auf Deinem Palworld Server"
description: "HP-Regeneration auf einem Palworld Server ändern"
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
short_title: "HP-Regeneration ändern"
sort: 13
related: ["gameserver/palworld/change-equipment-durability", "gameserver/palworld/change-guild-settings", "gameserver/palworld/change-max-dropped-items", "gameserver/palworld/change-pal-capture-rate"]
---

Du kannst anpassen, wie schnell sich die Lebenspunkte von Spielern und Pals regenerieren. Die Einstellungen stehen im **Expertenmodus**.

## HP-Regeneration im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellungen finden**\
   Wechsle oben in den **Expertenmodus** und klicke links unter **Einstellungen** auf die Kategorie **Spielraten**. Dort findest Du die Einstellungen **Lebensregeneration der Spieler**, **Lebensregeneration im Schlaf**, **Lebensregeneration der Pals** und **Lebensregeneration in der Palbox**. Alternativ suchst Du oben im Suchfeld nach „Lebensregeneration“ oder nach dem Schlüssel `PlayerAutoHPRegeneRate`.

3. **Werte ändern**\
   Trage die gewünschten Werte ein:

   | Einstellung | Erlaubt | Standard |
   |-------------|---------|----------|
   | **Lebensregeneration der Spieler** | `0,1` bis `5` | `1` |
   | **Lebensregeneration im Schlaf** | `0,1` bis `5` | `1` |
   | **Lebensregeneration der Pals** | `0,1` bis `5` | `1` |
   | **Lebensregeneration in der Palbox** | `0,1` bis `5` | `1` |

   Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## HP-Regeneration per SFTP ändern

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

4. **HP-Regeneration anpassen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin die folgenden Einträge und ändere nur die Werte:

   ```text
   PlayerAutoHPRegeneRate=1.000000
   PlayerAutoHpRegeneRateInSleep=1.000000
   PalAutoHPRegeneRate=1.000000
   PalAutoHpRegeneRateInSleep=1.000000
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

**Beispiele:**

| Wert | Beschreibung |
|------|-------------|
| `0.5` | Langsamere Regeneration |
| `1.0` | Standard |
| `2.0` | Doppelte Regeneration |
| `5.0` | 5-fache Regeneration |
