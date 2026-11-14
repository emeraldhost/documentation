---
slug: "performance-verbessern"
language: "de"
title: "So verbesserst Du die Performance auf Deinem Minecraft Java Edition Server"
description: "Performance auf einem Minecraft Java Edition Server verbessern"
tags: []
date: "2026-08-20"
visibility: "public"
updated: "2026-11-09"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Performance verbessern"
sort: 10
related: ["gameserver/minecraft/fix-server-crashes", "gameserver/minecraft/grant-op-rights", "gameserver/minecraft/increase-slots", "gameserver/minecraft/install-mods"]
---

## Lag verstehen

Ein Minecraft-Server berechnet die Spielwelt in sogenannten Ticks – **20 Ticks pro Sekunde (TPS)** sind der Normalwert. Schafft der Server die 20 TPS nicht mehr, läuft alles spürbar langsamer: Mobs bewegen sich ruckartig, Pflanzen wachsen verzögert und abgebaute Blöcke tauchen kurz wieder auf.

Nicht jedes „Lag“ ist Server-Lag – drei Dinge werden oft verwechselt:

- **Server-Lag**: Die TPS liegen unter 20. Betrifft alle Spieler gleichzeitig.
- **Verbindungs-Lag**: Ein hoher Ping zwischen Spieler und Server. Betrifft nur einzelne Spieler – der Server kann dabei stabile 20 TPS haben.
- **Client-FPS**: Eine niedrige Bildrate entsteht auf dem PC des Spielers und hat mit dem Server nichts zu tun.

In dieser Anleitung geht es um Server-Lag – und darum, wie Du seine Ursache findest und behebst.

## So findest Du die Ursache mit spark

[spark](https://spark.lucko.me/) ist ein kostenloser Performance-Profiler für Minecraft-Server. Er zeigt Dir die aktuellen TPS, die Auslastung des Servers und vor allem, **was genau** die Tickzeit verbraucht – statt zu raten, siehst Du die Ursache schwarz auf weiß.

> [!TIP]
> Eine ausführliche Anleitung zu spark auf allen Plattformen – inklusive Lag-Spitzen, Report-Ansichten und typischer Problem-Muster – findest Du in [spark einrichten](/tutorials/gameserver/minecraft/addons/setup-spark).

> [!NOTE]
> **spark ist in Paper bereits enthalten**\
> Seit Minecraft **1.21** liefert Paper spark direkt mit. Läuft Dein Server mit Paper 1.21 oder neuer, musst Du nichts installieren – die Befehle unten funktionieren sofort.

### spark installieren

Für ältere Versionen oder andere Server-Software lädst Du spark von [spark.lucko.me](https://spark.lucko.me/download) herunter (Mod-Versionen alternativ über [Modrinth](https://modrinth.com/mod/spark)):

1. **Passende Version herunterladen**\
   Wähle **Bukkit**, wenn Dein Server mit Paper, Purpur oder Spigot läuft, bzw. **Forge**, **NeoForge** oder **Fabric** für Mod-Server. Auf Fabric benötigt spark zusätzlich die [Fabric API](https://modrinth.com/mod/fabric-api).

2. **Datei hochladen**\
   Lade die `.jar`-Datei auf Plugin-Servern in den `plugins`-Ordner hoch (siehe [Plugins installieren](/tutorials/gameserver/minecraft/install-plugins)), auf Mod-Servern in den `mods`-Ordner (siehe [Mods hinzufügen](/tutorials/gameserver/minecraft/install-mods)).

3. **Server neu starten**\
   Starte Deinen Server neu, damit spark geladen wird.

### spark verwenden

Die Befehle kannst Du im Spiel (mit [OP-Rechten](/tutorials/gameserver/minecraft/grant-op-rights)) oder über die Konsole in der Verwaltung ausführen.

> [!WARNING]
> In der Konsole müssen alle Befehle ohne `/` eingegeben werden!

| Befehl | Beschreibung |
| ------ | ------------ |
| `/spark tps` | Zeigt die aktuellen TPS und die CPU-Auslastung an |
| `/spark health` | Zeigt einen Gesundheitsbericht mit TPS, CPU-, RAM- und Festplatten-Auslastung |
| `/spark profiler start` | Startet den Profiler |
| `/spark profiler stop` | Stoppt den Profiler und erstellt den Report-Link |

### Einen Profiler-Report erstellen

1. **Profiler starten**\
   Führe `/spark profiler start` aus, während der Lag gerade auftritt.

2. **Server normal bespielen**\
   Lass den Profiler 5–10 Minuten laufen, damit genug Daten zusammenkommen.

3. **Profiler stoppen**\
   Führe `/spark profiler stop` aus. spark gibt Dir einen Link zum fertigen Report aus.

4. **Report öffnen**\
   Öffne den Link im Browser.

### Den Report lesen

Der spark-Viewer zeigt einen Aufrufbaum mit Prozentwerten: Je höher der Wert, desto mehr Tickzeit verbraucht der Eintrag. Klappe die größten Einträge auf und arbeite Dich nach unten. Grobe Faustregeln:

- **Entity-Einträge weit oben** (z.B. `entityTick`): Zu viele Mobs, Items oder Hopper – siehe die Maßnahmen weiter unten.
- **Chunk- oder Weltgenerierungs-Einträge**: Es werden zu viele Chunks geladen oder neu generiert – senke die View-Distance und setze eine Welt-Grenze.
- **Ein Plugin- oder Mod-Name weit oben**: Dieses Plugin verursacht den Lag – aktualisiere es, konfiguriere es sparsamer oder entferne es.

## Schnelle Stellschrauben

> [!TIP]
> Erstelle vor größeren Änderungen an der Konfiguration ein [Backup](/tutorials/gameserver/minecraft/create-backup).

### server.properties

Die beiden wirksamsten Einstellungen stehen in der Datei `server.properties`:

- **`view-distance`** bestimmt, wie viele Chunks der Server um jeden Spieler lädt und versendet. Weniger Chunks bedeuten deutlich weniger Last – wie Du den Wert sinnvoll setzt, zeigt [View-Distance ändern](/tutorials/gameserver/minecraft/change-view-distance).
- **`simulation-distance`** bestimmt, in welchem Umkreis Mobs, Redstone und Pflanzen aktiv berechnet werden. Eine niedrigere Simulation-Distance spart oft am meisten Tickzeit – Details in [Simulation-Distance ändern](/tutorials/gameserver/minecraft/change-simulation-distance).

### Paper-Konfiguration

Läuft Dein Server mit Paper oder Purpur, kannst Du Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) verbinden und in der Datei `config/paper-world-defaults.yml` weitere Optimierungen vornehmen. Alle Einstellungen sind in der [offiziellen Paper-Dokumentation](https://docs.papermc.io/paper/reference/world-configuration) beschrieben – diese hier bringen nachweislich etwas:

| Einstellung | Standard | Wirkung |
| ----------- | -------- | ------- |
| `misc.redstone-implementation` | `VANILLA` | `ALTERNATE_CURRENT` berechnet Redstone deutlich effizienter |
| `environment.optimize-explosions` | `false` | `true` beschleunigt Explosionen (TNT, Creeper) durch gecachte Entity-Abfragen |
| `hopper.disable-move-event` | `false` | `true` deaktiviert das `InventoryMoveItemEvent` und entlastet Server mit vielen Hoppern |
| `collisions.max-entity-collisions` | `8` | Ein niedrigerer Wert (z.B. `4`) reduziert die Last bei großen Mob-Ansammlungen |

Starte den Server nach jeder Änderung neu.

> [!WARNING]
> Aktiviere `hopper.disable-move-event` nur, wenn keines Deiner Plugins auf dieses Event angewiesen ist (z.B. Schutz-Plugins, die Item-Bewegungen protokollieren).

## Die richtige Server-Software

Vanilla ist die mit Abstand langsamste Server-Software. **Paper** enthält hunderte Performance-Optimierungen und ist deshalb auf EmeraldHost-Servern standardmäßig vorinstalliert. **Purpur** baut auf Paper auf und bietet zusätzliche Konfigurationsmöglichkeiten.

Läuft Dein Server noch mit Vanilla und benötigst Du keine Mods, ist der Wechsel zu Paper die wirksamste einzelne Maßnahme. Die Software wechselst Du über das Feld **Software** im Config-Editor der Verwaltung – die einzelnen Schritte findest Du in [Version ändern](/tutorials/gameserver/minecraft/change-version).

## Weitere Maßnahmen gegen Lag

Die häufigsten Lag-Quellen in der Praxis – und was dagegen hilft:

- **Zu viele Entities**: Riesige Mob-Farmen, tausende Items am Boden oder lange Hopper-Ketten kosten viel Tickzeit. Begrenze die Größe von Farmen, sammle Item-Drops zeitnah auf und ersetze unnötige Hopper (z.B. durch Wassertransport).
- **Große Redstone-Anlagen**: Dauerhaft laufende Clocks und Maschinen ticken auch dann, wenn niemand sie benutzt. Baue Abschaltungen ein.
- **Weit verstreute Spieler**: Jeder Spieler lädt seinen eigenen Chunk-Bereich. Eine [Welt-Grenze](/tutorials/gameserver/minecraft/change-world-border) hält die Welt kompakt und verhindert, dass ständig neue Chunks generiert werden müssen.
- **Zu viele Plugins oder Mods**: Jedes Plugin kostet Leistung. Entferne, was Du nicht nutzt – der spark-Report zeigt Dir, welche Plugins am meisten Zeit verbrauchen.

## Wenn der RAM dauerhaft voll ist

Zeigt `/spark health` dauerhaft eine fast volle RAM-Auslastung, hilft auch die beste Optimierung nicht mehr: Mehr Spieler, Plugins und Mods benötigen schlicht mehr Arbeitsspeicher. In diesem Fall solltest Du Deinen Server upgraden mit mehr RAM.

## Tägliche Neustarts

Ein täglicher Neustart Deines Servers kann Speicherlecks (RAM-Leaks) beheben und die Performance stabil halten.

> [!NOTE]
> Seit EmeraldHost 2.0 kannst Du automatische Neustarts und Backups selbst in der Verwaltung unter **Geplante Aufgaben** einrichten, siehe [Geplante Aufgaben einrichten](/tutorials/gameserver/set-up-scheduled-tasks).
