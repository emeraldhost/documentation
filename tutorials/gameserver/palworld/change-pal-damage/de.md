---
slug: "pal-schaden-aendern"
language: "de"
title: "So änderst Du den Pal-Schaden auf Deinem Palworld Server"
description: "Pal-Schadensmultiplikator auf einem Palworld Server ändern"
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
short_title: "Pal-Schaden ändern"
sort: 18
related: ["gameserver/palworld/change-max-dropped-items", "gameserver/palworld/change-pal-capture-rate", "gameserver/palworld/change-pal-spawn-rate", "gameserver/palworld/change-player-damage"]
---

Du kannst anpassen, wie viel Schaden Pals austeilen und einstecken. Die Einstellungen stehen im **Expertenmodus**.

## Pal-Schaden im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellungen finden**\
   Wechsle oben in den **Expertenmodus** und klicke links unter **Einstellungen** auf die Kategorie **Spielraten**. Dort findest Du die Einstellungen **Schaden durch Pals** und **Schaden an Pals**. Alternativ suchst Du oben im Suchfeld nach „Schaden“ oder nach dem Schlüssel `PalDamageRateAttack`.

3. **Werte ändern**\
   Trage die gewünschten Werte ein:

   | Einstellung | Erlaubt | Standard |
   |-------------|---------|----------|
   | **Schaden durch Pals** | `0,1` bis `5` | `1` |
   | **Schaden an Pals** | `0,1` bis `5` | `1` |

   Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## Pal-Schaden per SFTP ändern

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

4. **Pal-Schaden anpassen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin die folgenden Einträge und ändere nur die Werte:

   ```text
   PalDamageRateAttack=1.000000
   PalDamageRateDefense=1.000000
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

**Beispiele:**

| Wert | Schaden durch Pals | Schaden an Pals |
|------|--------------------|-----------------|
| `0.5` | Pals teilen halben Schaden aus | Pals nehmen halben Schaden und halten mehr aus |
| `1.0` | Standard | Standard |
| `2.0` | Pals teilen doppelten Schaden aus | Pals nehmen doppelten Schaden und halten weniger aus |

## Alle Parameter

| Einstellung im Config-Editor | Eintrag in der Datei | Standard | Beschreibung |
|------------------------------|----------------------|----------|-------------|
| **Schaden durch Pals** | `PalDamageRateAttack` | `1.0` | Wie viel Schaden Pals anrichten. Höher macht Pals im Kampf stärker. |
| **Schaden an Pals** | `PalDamageRateDefense` | `1.0` | Wie viel Schaden Pals erleiden. Höher heißt, Pals halten weniger aus. |
