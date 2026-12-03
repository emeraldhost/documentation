---
slug: "bots-hinzufuegen"
language: "de"
title: "So fügst Du Bots auf Deinem Insurgency: Sandstorm Server hinzu"
description: "Bots auf einem Insurgency: Sandstorm Server hinzufügen"
tags: []
date: "2026-06-23"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["insurgency-sandstorm"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Bots hinzufügen"
sort: 3
related: ["gameserver/insurgency-sandstorm/add-admins", "gameserver/insurgency-sandstorm/add-mods", "gameserver/insurgency-sandstorm/add-mutators", "gameserver/insurgency-sandstorm/additional-parameters"]
---

Bots (KI-Gegner und -Mitspieler) eignen sich, um Koop-Modi wie Checkpoint zu füllen oder die Schwierigkeit anzupassen. Die wichtigsten Bot-Einstellungen stellst Du im **Config-Editor** ein, er schreibt sie in die Datei `Game.ini`.

## Bots im Config-Editor einstellen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor** und öffne die Gruppe **Koop und Bots**.

3. **Werte anpassen**\
   Passe die gewünschten Felder an:

   | Feld | Standard | Beschreibung |
   |------|----------|--------------|
   | **Stärke der KI** | `0,5` | Wie gut die KI-Gegner im Koop zielen und reagieren, von `0` (leicht) bis `1` (schwer) |
   | **Verbündete Bots** | `4` | Wie viele KI-Mitspieler im Koop auf Deiner Seite kämpfen, wenn Plätze frei sind |
   | **Mindestens Gegner** | `6` | Wie viele KI-Gegner im Koop mindestens gleichzeitig unterwegs sind |
   | **Höchstens Gegner** | `12` | Wie viele KI-Gegner im Koop höchstens gleichzeitig unterwegs sind. Mehr Gegner brauchen mehr Leistung. |
   | **Bots im Versus** | aus | Füllt auch in Versus-Modi freie Plätze mit Bots auf |
   | **Start mit Fahrzeugen** (Expertenmodus) | an | Im Koop starten die Spieler auf Karten, die das unterstützen, mit einer Fahrzeugfahrt ins Einsatzgebiet |

4. **Speichern**\
   Speichere die Einstellungen. Der **Config-Editor** stoppt Deinen Server dafür vorher, weil der Server die `Game.ini` beim Beenden selbst neu schreibt.

## Bot-Anzahl im Versus (Game.ini)

Für die Anzahl der Bots pro Team in Versus-Modi gibt es kein eigenes Feld. Diesen Wert trägst Du direkt in die `Game.ini` ein.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Game.ini öffnen**\
   Die Datei `Game.ini` befindet sich im Verzeichnis `Insurgency/Saved/Config/LinuxServer/`. Öffne sie.

4. **Bot-Anzahl eintragen**\
   Ergänze im Abschnitt `[/Script/Insurgency.INSMultiplayerMode]` den Wert `BotQuota`. Fehlt der Abschnitt, füge ihn hinzu:

   ```ini
   [/Script/Insurgency.INSMultiplayerMode]
   BotQuota=5
   ```

   `BotQuota` füllt jedes Team bis zu diesem Wert mit Bots auf. Das wirkt nur, wenn im **Config-Editor** der Schalter **Bots im Versus** eingeschaltet ist.

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

> [!WARNING]
> Bearbeite die `Game.ini` nur bei gestopptem Server. Änderungen an einer laufenden Instanz werden beim Beenden überschrieben.
