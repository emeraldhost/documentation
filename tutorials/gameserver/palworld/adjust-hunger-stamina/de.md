---
slug: "hunger-ausdauer-anpassen"
language: "de"
title: "So passt Du Hunger und Ausdauer auf Deinem Palworld Server an"
description: "Hunger und Ausdauer auf einem Palworld Server anpassen"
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
short_title: "Hunger & Ausdauer anpassen"
sort: 14
related: ["gameserver/palworld/add-admin", "gameserver/palworld/broadcast-message", "gameserver/palworld/change-day-night-speed", "gameserver/palworld/change-drop-rate"]
---

Du kannst einstellen, wie schnell Hunger und Ausdauer bei Spielern und Pals abnehmen. Die Einstellungen stehen im **Expertenmodus**.

## Hunger und Ausdauer im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellungen finden**\
   Wechsle oben in den **Expertenmodus** und klicke links unter **Einstellungen** auf die Kategorie **Spielraten**. Dort findest Du die Einstellungen **Hunger der Spieler**, **Ausdauerverbrauch der Spieler**, **Hunger der Pals** und **Ausdauerverbrauch der Pals**. Alternativ suchst Du oben im Suchfeld nach „Hunger“ oder nach dem Schlüssel `PlayerStomachDecreaceRate`.

3. **Werte ändern**\
   Trage die gewünschten Werte ein:

   | Einstellung | Erlaubt | Standard |
   |-------------|---------|----------|
   | **Hunger der Spieler** | `0,1` bis `5` | `1` |
   | **Ausdauerverbrauch der Spieler** | `0,1` bis `5` | `1` |
   | **Hunger der Pals** | `0,1` bis `5` | `1` |
   | **Ausdauerverbrauch der Pals** | `0,1` bis `5` | `1` |

   Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## Hunger und Ausdauer per SFTP ändern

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

4. **Werte anpassen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin die folgenden Einträge und ändere nur die Werte:

   ```text
   PlayerStomachDecreaceRate=1.000000
   PlayerStaminaDecreaceRate=1.000000
   PalStomachDecreaceRate=1.000000
   PalStaminaDecreaceRate=1.000000
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

**Beispiele:**

| Wert | Beschreibung |
|------|-------------|
| `0.5` | Langsamer Verbrauch (einfacher) |
| `1.0` | Standard |
| `2.0` | Schnellerer Verbrauch (schwieriger) |

> [!NOTE]
> Die Schreibweise `Decreace` im Parameter ist beabsichtigt und muss genau so übernommen werden.
