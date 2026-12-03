---
slug: "drop-rate-aendern"
language: "de"
title: "So änderst Du die Drop-Rate auf Deinem Palworld Server"
description: "Drop-Rate auf einem Palworld Server ändern"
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
short_title: "Drop-Rate ändern"
sort: 7
related: ["gameserver/palworld/adjust-hunger-stamina", "gameserver/palworld/change-day-night-speed", "gameserver/palworld/change-egg-hatching-time", "gameserver/palworld/change-equipment-durability"]
---

Du kannst die Menge an Items anpassen, die beim Sammeln und von besiegten Gegnern fallen. **Sammelertrag** gilt für Ressourcen beim Abbauen und Sammeln, **Beute von Gegnern** für besiegte Gegner und Pals.

## Drop-Rate im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellungen finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Spielraten**. Dort findest Du die Einstellungen **Sammelertrag** und **Beute von Gegnern**. Alternativ suchst Du oben im Suchfeld nach „Sammelertrag“, im **Expertenmodus** auch nach dem Schlüssel `CollectionDropRate`.

3. **Werte ändern**\
   Trage die gewünschten Werte ein:

   | Einstellung | Erlaubt | Standard |
   |-------------|---------|----------|
   | **Sammelertrag** | `0,5` bis `3` | `1` |
   | **Beute von Gegnern** | `0,5` bis `3` | `1` |

   Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## Drop-Rate per SFTP ändern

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

4. **Drop-Rate anpassen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin die folgenden Einträge und ändere nur die Werte:

   ```text
   CollectionDropRate=1.000000
   EnemyDropItemRate=1.000000
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

**Beispiele:**

| Wert | Beschreibung |
|------|-------------|
| `0.5` | Halbe Drops |
| `1.0` | Standard |
| `2.0` | Doppelte Drops |
| `3.0` | 3-fache Drops, der Höchstwert im Config-Editor |
