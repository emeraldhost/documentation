---
slug: "spieler-schaden-aendern"
language: "de"
title: "So änderst Du den Spieler-Schaden auf Deinem Palworld Server"
description: "Spieler-Schadensmultiplikator auf einem Palworld Server ändern"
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
short_title: "Spieler-Schaden ändern"
sort: 29
related: ["gameserver/palworld/change-pal-damage", "gameserver/palworld/change-pal-spawn-rate", "gameserver/palworld/change-server-name", "gameserver/palworld/change-structure-damage"]
---

Du kannst anpassen, wie viel Schaden Spieler austeilen und einstecken. Die Einstellungen stehen im **Expertenmodus**.

## Spieler-Schaden im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellungen finden**\
   Wechsle oben in den **Expertenmodus** und klicke links unter **Einstellungen** auf die Kategorie **Spielraten**. Dort findest Du die Einstellungen **Schaden durch Spieler** und **Schaden an Spielern**. Alternativ suchst Du oben im Suchfeld nach „Schaden“ oder nach dem Schlüssel `PlayerDamageRateAttack`.

3. **Werte ändern**\
   Trage die gewünschten Werte ein:

   | Einstellung | Erlaubt | Standard |
   |-------------|---------|----------|
   | **Schaden durch Spieler** | `0,1` bis `5` | `1` |
   | **Schaden an Spielern** | `0,1` bis `5` | `1` |

   Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## Spieler-Schaden per SFTP ändern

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

4. **Spieler-Schaden anpassen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin die folgenden Einträge und ändere nur die Werte:

   ```text
   PlayerDamageRateAttack=1.000000
   PlayerDamageRateDefense=1.000000
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

**Beispiele:**

| Wert | Schaden durch Spieler | Schaden an Spielern |
|------|-----------------------|---------------------|
| `0.5` | Spieler teilen halben Schaden aus | Spieler nehmen halben Schaden und halten mehr aus |
| `1.0` | Standard | Standard |
| `2.0` | Spieler teilen doppelten Schaden aus | Spieler nehmen doppelten Schaden und halten weniger aus |

## Alle Parameter

| Einstellung im Config-Editor | Eintrag in der Datei | Standard | Beschreibung |
|------------------------------|----------------------|----------|-------------|
| **Schaden durch Spieler** | `PlayerDamageRateAttack` | `1.0` | Wie viel Schaden Spieler anrichten. Höher macht Spieler im Kampf stärker. |
| **Schaden an Spielern** | `PlayerDamageRateDefense` | `1.0` | Wie viel Schaden Spieler erleiden. Höher heißt, Spieler halten weniger aus. |
