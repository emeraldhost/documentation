---
slug: "gebaeudeschaden-aendern"
language: "de"
title: "So änderst Du den Gebäudeschaden auf Deinem Palworld Server"
description: "Gebäudeschaden auf einem Palworld Server ändern"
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
short_title: "Gebäudeschaden ändern"
sort: 10
related: ["gameserver/palworld/change-player-damage", "gameserver/palworld/change-server-name", "gameserver/palworld/change-work-speed", "gameserver/palworld/change-xp-rate"]
---

Du kannst anpassen, wie viel Schaden Gebäude und Strukturen nehmen. **Schaden an Gebäuden** gilt für Schaden durch Angriffe, **Verfall von Gebäuden** für den Verfall von Gebäuden außerhalb einer Basis.

## Gebäudeschaden im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellungen finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Welt und Basen**. Dort findest Du die Einstellungen **Schaden an Gebäuden** und **Verfall von Gebäuden**. Alternativ suchst Du oben im Suchfeld nach „Gebäuden“, im **Expertenmodus** auch nach dem Schlüssel `BuildObjectDamageRate`.

3. **Werte ändern**\
   Trage die gewünschten Werte ein:

   | Einstellung | Erlaubt | Standard |
   |-------------|---------|----------|
   | **Schaden an Gebäuden** | `0,5` bis `3` | `1` |
   | **Verfall von Gebäuden** | `0` bis `10` | `1` |

   Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. **Ohne Neustart** ist hier nicht möglich, weil der Server die `PalWorldSettings.ini` beim Stoppen überschreibt.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

## Gebäudeschaden per SFTP ändern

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

4. **Gebäudeschaden anpassen**\
   Alle Einstellungen stehen in einer einzigen Zeile `OptionSettings=(...)`. Suche darin die folgenden Einträge und ändere nur die Werte:

   ```text
   BuildObjectDamageRate=1.000000
   BuildObjectDeteriorationDamageRate=1.000000
   ```

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

**Beispiele:**

| Wert | Schaden an Gebäuden | Verfall von Gebäuden |
|------|---------------------|----------------------|
| `0` | im Config-Editor nicht möglich (kleinster Wert: `0,5`) | Kein Verfall |
| `0.5` | Halber Schaden | Halb so schneller Verfall |
| `1.0` | Standard | Standard |
| `2.0` | Doppelter Schaden | Doppelt so schneller Verfall |
