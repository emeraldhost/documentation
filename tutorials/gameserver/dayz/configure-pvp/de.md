---
slug: "pvp-einstellen"
language: "de"
title: "So stellst Du PvP und PvE auf Deinem DayZ Server ein"
description: "PvP und PvE auf einem DayZ Server einstellen"
tags: []
date: "2026-04-08"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["dayz"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "PvP einstellen"
sort: 7
related: ["gameserver/dayz/change-map", "gameserver/dayz/change-time", "gameserver/dayz/create-backup", "gameserver/dayz/download-savegame"]
---

Du kannst den Schaden an Basen und Behältern im **Config-Editor** und den Schaden zwischen Spielern über die `serverDZ.cfg` anpassen.

## Im Config-Editor

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Einstellungen anpassen**\
   Im Bereich **Welt und Zeit** findest Du diese Schalter:

   | Schalter | Beschreibung |
   |-------------|-------------|
   | **Kein Schaden an Basen** | Eingeschaltet können gebaute Zäune, Tore und Türme nicht mehr beschädigt oder zerstört werden. |
   | **Kein Schaden an Zelten und Kisten** | Eingeschaltet nehmen Zelte, Fässer und Kisten keinen Schaden mehr. |
   | **cfggameplay.json der Mission nutzen** (Expertenmodus) | Lädt die Datei `cfggameplay.json` der Mission für erweiterte Gameplay-Einstellungen. |

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

## In der serverDZ.cfg

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **serverDZ.cfg öffnen**\
   Öffne die Datei `serverDZ.cfg` im Hauptverzeichnis Deines Servers.

4. **Einstellung anpassen**\
   Suche den folgenden Wert und passe ihn an. Fehlt die Zeile, füge sie hinzu:

   ```text
   disableDamageSystem = 0;
   ```

   | Einstellung | Beschreibung | Werte |
   |-------------|-------------|-------|
   | `disableDamageSystem` | Schadenssystem (PvP) | `0` = aktiviert, `1` = deaktiviert |

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

> [!TIP]
> Für einen reinen **PvE-Server** setze `disableDamageSystem = 1`. Spieler können sich dann nicht gegenseitig verletzen.

> [!NOTE]
> Erweiterte Gameplay-Einstellungen wie Mechaniken, Bewegung und mehr kannst Du in der `cfggameplay.json` im Ordner der Mission konfigurieren, sobald der Schalter **cfggameplay.json der Mission nutzen** eingeschaltet ist.
