---
slug: "ausruestungs-haltbarkeit-aendern"
language: "de"
title: "So änderst Du die Ausrüstungs-Haltbarkeit auf Deinem Palworld Server"
description: "Ausrüstungs-Haltbarkeit auf einem Palworld Server ändern"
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
short_title: "Ausrüstungs-Haltbarkeit ändern"
sort: 3
related: ["gameserver/palworld/change-drop-rate", "gameserver/palworld/change-egg-hatching-time", "gameserver/palworld/change-guild-settings", "gameserver/palworld/change-hp-regeneration"]
---

Du kannst anpassen, wie schnell sich Ausrüstung und Werkzeuge abnutzen. Im Dashboard heißt die Einstellung **Verschleiß der Ausrüstung** und steht im **Expertenmodus**.

## Haltbarkeit im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellung finden**\
   Wechsle oben in den **Expertenmodus** und klicke links unter **Einstellungen** auf die Kategorie **Spielraten**. Dort findest Du die Einstellung **Verschleiß der Ausrüstung**. Alternativ suchst Du oben im Suchfeld nach „Verschleiß“ oder nach dem Schlüssel `EquipmentDurabilityDamageRate`.

3. **Wert ändern**\
   Trage den gewünschten Wert ein. Erlaubt sind `0` bis `5`, der Standardwert ist `1`. Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## Haltbarkeit per SFTP ändern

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

4. **Haltbarkeit anpassen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin den folgenden Eintrag und ändere nur den Wert:

   ```text
   EquipmentDurabilityDamageRate=1.000000
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

**Beispiele:**

| Wert | Beschreibung |
|------|-------------|
| `0` | Kein Verfall |
| `0.5` | Langsamerer Verfall |
| `1.0` | Standard |
| `2.0` | Schnellerer Verfall |
