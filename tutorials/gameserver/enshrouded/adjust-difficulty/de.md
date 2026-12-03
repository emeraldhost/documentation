---
slug: "schwierigkeit-anpassen"
language: "de"
title: "So passt Du die Schwierigkeit auf Deinem Enshrouded Server an"
description: "Schwierigkeit auf einem Enshrouded Server anpassen"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Schwierigkeit anpassen"
sort: 7
related: ["gameserver/enshrouded/add-admin", "gameserver/enshrouded/add-savegame", "gameserver/enshrouded/change-server-password", "gameserver/enshrouded/control-automatic-updates"]
---

Enshrouded bietet vier vordefinierte Schwierigkeitsgrade sowie die Möglichkeit, über **Benutzerdefiniert** jede einzelne Spieleinstellung individuell festzulegen. Beides stellst Du in der Verwaltung im **Config-Editor** ein.

## Voreinstellung wählen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Schwierigkeit auswählen**\
   Wähle in der Kategorie **Allgemein** im Feld **Schwierigkeit** den gewünschten Wert:

   | Auswahl | Wert in der Datei | Beschreibung |
   |------|------|-------------|
   | **Standard** | `Default` | Ausgewogenes Standard-Erlebnis |
   | **Entspannt** | `Relaxed` | Weniger Gegner, mehr Ressourcen |
   | **Schwer** | `Hard` | Mehr und stärkere Gegner |
   | **Überleben** | `Survival` | Zusätzliche Survival-Mechaniken (Hunger, härtere Strafen) |
   | **Benutzerdefiniert** | `Custom` | Alle Werte frei einstellbar (siehe unten) |

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!NOTE]
> Die Verwaltung schreibt die gewählte Schwierigkeit bei jedem Start als `gameSettingsPreset` in die `enshrouded_server.json`. Änderst Du `gameSettingsPreset` direkt in der Datei, wird der Wert beim nächsten Start überschrieben.

## Benutzerdefinierte Werte einstellen

Die einzelnen Spieleinstellungen wirken nur mit der Schwierigkeit **Benutzerdefiniert**. Solange eine andere Schwierigkeit gewählt ist, sind die Felder im Config-Editor gesperrt.

1. **Benutzerdefiniert wählen**\
   Stelle im **Config-Editor** in der Kategorie **Allgemein** das Feld **Schwierigkeit** auf **Benutzerdefiniert**.

2. **Werte anpassen**\
   Passe die Werte in den Kategorien **Spieler**, **Welt** und **Gegner** an (siehe Tabellen unten).

3. **Speichern**\
   Speichere Deine Änderungen. Enshrouded schreibt die `enshrouded_server.json` beim Beenden selbst neu, deshalb stoppt der Config-Editor einen laufenden Server zum Speichern.

Die Werte stehen in der `enshrouded_server.json` im Abschnitt `gameSettings`. Bearbeitest Du die Datei lieber per [SFTP](/tutorials/gameserver/establish-sftp-connection), stoppe Deinen Server vorher, sonst überschreibt er Deine Änderungen beim Beenden. Zeiten stehen in der Datei in Nanosekunden, im Config-Editor in Minuten.

### Spieler

| Feld im Config-Editor | Schlüssel | Bereich | Standard |
|-----------|---------|-------------|-------------|
| **Lebenspunkte** | `playerHealthFactor` | `0.25` – `4` | `1` |
| **Mana** | `playerManaFactor` | `0.25` – `4` | `1` |
| **Ausdauer** | `playerStaminaFactor` | `0.25` – `4` | `1` |
| **Körperwärme** | `playerBodyHeatFactor` | `0.5` – `2` | `1` |
| **Tauchzeit** | `playerDivingTimeFactor` | `0.5` – `2` | `1` |
| **Haltbarkeit von Waffen** | `enableDurability` | ein / aus | ein |
| **Hunger kostet Leben** | `enableStarvingDebuff` | ein / aus | aus |
| **Dauer von Essens-Boni** | `foodBuffDurationFactor` | `0.5` – `2` | `1` |
| **Zeit bis zum Verhungern** | `fromHungerToStarving` | `5` – `20` Minuten | `10` Minuten |
| **Grabstein beim Tod** | `tombstoneMode` | **Materialien aus dem Rucksack**, **Alles**, **Kein Grabstein** | **Materialien aus dem Rucksack** |
| **Turbulenzen beim Gleiten** | `enableGliderTurbulences` | ein / aus | ein |
| **Erfahrung aus Kämpfen** | `experienceCombatFactor` | `0.25` – `2` | `1` |
| **Erfahrung aus Abbau** | `experienceMiningFactor` | `0` – `2` | `1` |
| **Erfahrung aus Erkundung und Quests** | `experienceExplorationQuestsFactor` | `0.25` – `2` | `1` |
| **Kosten für Fähigkeiten** (Expertenmodus) | `perkCostFactor` | `0.25` – `2` | `1` |
| **Rückerstattung beim Zurücksetzen** (Expertenmodus) | `perkUpgradeRecyclingFactor` | `0` – `1` | `0.5` |

### Welt

| Feld im Config-Editor | Schlüssel | Bereich | Standard |
|-----------|---------|-------------|-------------|
| **Zeit im Nebel** | `shroudTimeFactor` | `0.5` – `2` | `1` |
| **Wetter** | `weatherFrequency` | **Aus**, **Selten**, **Normal**, **Häufig** | **Normal** |
| **Angeln** | `fishingDifficulty` | **Sehr leicht** bis **Sehr schwer** | **Normal** |
| **Abbautempo** | `miningDamageFactor` | `0.5` – `2` | `1` |
| **Pflanzenwachstum** | `plantGrowthSpeedFactor` | `0.25` – `2` | `1` |
| **Rohstoffmenge** | `resourceDropStackAmountFactor` | `0.25` – `2` | `1` |
| **Tempo der Werkstätten** | `factoryProductionSpeedFactor` | `0.25` – `2` | `1` |
| **Länge des Tages** | `dayTimeDuration` | `2` – `60` Minuten | `30` Minuten |
| **Länge der Nacht** | `nightTimeDuration` | `2` – `60` Minuten | `12` Minuten |
| **Flüche im Nebel** | `curseModifier` | **Selten**, **Normal**, **Häufig** | **Normal** |
| **Flammenstufe für Altäre im Nebel** | `flameLevelFogRemoval` | `0` – `20` | `11` |

### Gegner

| Feld im Config-Editor | Schlüssel | Bereich | Standard |
|-----------|---------|-------------|-------------|
| **Anzahl der Gegner** | `randomSpawnerAmount` | **Wenige**, **Normal**, **Automatisch**, **Viele**, **Extrem** | **Normal** |
| **Gleichzeitige Angreifer** | `aggroPoolAmount` | **Wenige**, **Normal**, **Viele**, **Extrem** | **Normal** |
| **Schaden der Gegner** | `enemyDamageFactor` | `0.25` – `5` | `1` |
| **Leben der Gegner** | `enemyHealthFactor` | `0.25` – `4` | `1` |
| **Ausdauer der Gegner** | `enemyStaminaFactor` | `0.5` – `2` | `1` |
| **Wahrnehmung der Gegner** | `enemyPerceptionRangeFactor` | `0.5` – `2` | `1` |
| **Schaden der Bosse** | `bossDamageFactor` | `0.2` – `5` | `1` |
| **Leben der Bosse** | `bossHealthFactor` | `0.2` – `5` | `1` |
| **Angriffshäufigkeit** | `threatBonus` | `0.25` – `4` | `1` |
| **Friedliche Gegner** | `pacifyAllEnemies` | ein / aus | aus |
| **Zähmen bei Schreck** | `tamingStartleRepercussion` | **Fortschritt bleibt**, **Etwas Fortschritt geht verloren**, **Aller Fortschritt geht verloren** | **Etwas Fortschritt geht verloren** |

Felder mit dem Zusatz (Expertenmodus) siehst Du erst, wenn Du im **Config-Editor** in den **Expertenmodus** wechselst.
