---
slug: "coop-server-einrichten"
language: "de"
title: "So richtest Du einen Co-Op-Server auf Deinem Insurgency: Sandstorm Server ein"
description: "Co-Op-Server auf einem Insurgency: Sandstorm Server einrichten"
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
short_title: "Co-Op-Server einrichten"
sort: 5
related: ["gameserver/insurgency-sandstorm/set-map-cycle", "gameserver/insurgency-sandstorm/set-server-password", "gameserver/insurgency-sandstorm/team-kill-settings", "gameserver/insurgency-sandstorm/use-rcon"]
---

Im Co-Op-Modus (z.B. **Checkpoint**) spielst Du gemeinsam mit anderen Spielern gegen KI-Gegner. Dazu legst Du im **Config-Editor** ein Koop-Szenario fest und passt die Bot-Einstellungen an. Weitere Modus-Einstellungen trägst Du in die `Game.ini` ein.

## Schritt 1: Koop-Szenario festlegen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers und navigiere zum **Config-Editor**.

2. **Szenario und Map setzen**\
   Trage in der Gruppe **Allgemein** im Feld **Szenario** ein Checkpoint-Szenario ein, z.B.:

   ```text
   Scenario_Refinery_Checkpoint_Security
   ```

   Setze im Feld **Startkarte** die passende Karte (hier `Refinery`). Eine vollständige Liste findest Du unter [Szenario ändern](/tutorials/gameserver/insurgency-sandstorm/change-scenario).

## Schritt 2: Koop-Einstellungen anpassen

1. **Bot-Einstellungen anpassen**\
   Passe im **Config-Editor** in der Gruppe **Koop und Bots** die gewünschten Felder an und speichere die Einstellungen:

   | Feld | Standard | Beschreibung |
   |------|----------|--------------|
   | **Stärke der KI** | `0,5` | Wie gut die KI-Gegner zielen und reagieren, von `0` (leicht) bis `1` (schwer) |
   | **Verbündete Bots** | `4` | Wie viele KI-Mitspieler auf Deiner Seite kämpfen, wenn Plätze frei sind |
   | **Mindestens Gegner** | `6` | Wie viele KI-Gegner mindestens gleichzeitig unterwegs sind |
   | **Höchstens Gegner** | `12` | Wie viele KI-Gegner höchstens gleichzeitig unterwegs sind |
   | **Start mit Fahrzeugen** (Expertenmodus) | an | Die Spieler starten auf Karten, die das unterstützen, mit einer Fahrzeugfahrt ins Einsatzgebiet |

2. **Server stoppen**\
   Für die folgenden Werte gibt es kein eigenes Feld. Stoppe Deinen Server über die Verwaltung.

3. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

4. **Game.ini öffnen**\
   Die Datei `Game.ini` befindet sich im Verzeichnis `Insurgency/Saved/Config/LinuxServer/`. Öffne sie.

5. **Gegnerzahl skalieren (optional)**\
   Ergänze im Abschnitt `[/Script/Insurgency.INSCoopMode]` den folgenden Wert. Fehlt der Abschnitt, füge ihn hinzu:

   ```ini
   [/Script/Insurgency.INSCoopMode]
   MaxPlayersToScaleEnemyCount=8
   ```

   | Einstellung | Standard | Beschreibung |
   |-------------|----------|--------------|
   | `MaxPlayersToScaleEnemyCount` | `8` | Passt die Gegnerzahl an die Spieler-/Bot-Anzahl an |

6. **Checkpoint-Einstellungen anpassen (optional)**\
   Für den Checkpoint-Modus kannst Du zusätzlich folgenden Abschnitt verwenden:

   ```ini
   [/Script/Insurgency.INSCheckpointGameMode]
   DefendTimer=90
   DefendTimerFinal=180
   RetreatTimer=10
   RespawnDPR=0.1
   RespawnDelay=20
   PostCaptureRushTimer=30
   bForceSoloWaves=True
   ```

   | Einstellung | Standard | Beschreibung |
   |-------------|----------|--------------|
   | `DefendTimer` | `90` | Zeit zur Verteidigung gegen den Gegenangriff |
   | `DefendTimerFinal` | `180` | Verlängerung des Gegenangriffs am finalen Punkt |
   | `RetreatTimer` | `10` | Zeit, bis sich Bots nach einem Gegenangriff zurückziehen |
   | `RespawnDPR` | `0.1` | „Dead Player Ratio“, ab der das Bot-Team respawnt |
   | `RespawnDelay` | `20` | Respawn-Verzögerung der Bots |
   | `PostCaptureRushTimer` | `30` | Zeit, in der Bots nach der Zerstörung den Cache stürmen |
   | `bForceSoloWaves` | `True` | Aktiviert das Wellen-System aus dem lokalen Spiel |

7. **Server starten**\
   Speichere die Datei und starte Deinen Server.

> [!TIP]
> Weitere Bot-Einstellungen findest Du unter [Bots hinzufügen](/tutorials/gameserver/insurgency-sandstorm/add-bots).
