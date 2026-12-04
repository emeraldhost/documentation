---
slug: "performance-verbessern"
language: "de"
title: "So verbesserst Du die Performance auf Deinem Minecraft Java Edition Server"
description: "Performance auf einem Minecraft Java Edition Server verbessern"
tags: []
date: "2026-08-20"
visibility: "public"
updated: "2026-12-04"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Performance verbessern"
sort: 31
related: ["gameserver/minecraft/fix-server-crashes", "gameserver/minecraft/set-java-arguments", "gameserver/minecraft/increase-slots", "gameserver/minecraft/install-mods"]
---

Ruckelt Dein Minecraft Server, findest Du mit spark heraus, was die Leistung kostet. Danach drehst Du an den passenden Stellschrauben, zum Beispiel im **Config-Editor**.

## Lag verstehen

Ein Minecraft-Server berechnet die Spielwelt in sogenannten Ticks, **20 Ticks pro Sekunde (TPS)** sind der Normalwert. Schafft der Server die 20 TPS nicht mehr, läuft alles spürbar langsamer: Mobs bewegen sich ruckartig, Pflanzen wachsen verzögert und abgebaute Blöcke tauchen kurz wieder auf.

Nicht jedes „Lag“ ist Server-Lag. Drei Dinge werden oft verwechselt:

- **Server-Lag**: Die TPS liegen unter 20. Betrifft alle Spieler gleichzeitig.
- **Verbindungs-Lag**: Ein hoher Ping zwischen Spieler und Server. Betrifft nur einzelne Spieler, der Server kann dabei stabile 20 TPS haben.
- **Client-FPS**: Eine niedrige Bildrate entsteht auf dem PC des Spielers und hat mit dem Server nichts zu tun.

In dieser Anleitung geht es um Server-Lag und darum, wie Du seine Ursache findest und behebst.

## So findest Du die Ursache mit spark

[spark](https://spark.lucko.me/) ist ein kostenloser Performance-Profiler für Minecraft-Server. Er zeigt Dir die aktuellen TPS, die Auslastung des Servers und vor allem, **was genau** die Tickzeit verbraucht. Statt zu raten, siehst Du die Ursache schwarz auf weiß.

> [!TIP]
> Eine ausführliche Anleitung zu spark auf allen Plattformen, inklusive Lag-Spitzen, Report-Ansichten und typischer Problem-Muster, findest Du in [spark einrichten](/tutorials/gameserver/minecraft/addons/setup-spark).

> [!NOTE]
> **spark ist in Paper bereits enthalten**\
> Seit Minecraft **1.21** liefert Paper spark direkt mit. Läuft Dein Server mit Paper 1.21 oder neuer, musst Du nichts installieren, die Befehle unten funktionieren sofort.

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

![Karte „Live Konsole“ mit den Startzeilen des Servers, das Eingabefeld mit dem Befehl spark profiler start ist markiert](images/01-konsole-spark.webp)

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

- **Entity-Einträge weit oben** (z.B. `entityTick`): Zu viele Mobs, Items oder Hopper, siehe die Maßnahmen weiter unten.
- **Chunk- oder Weltgenerierungs-Einträge**: Es werden zu viele Chunks geladen oder neu generiert. Senke die Sichtweite und setze eine Welt-Grenze.
- **Ein Plugin- oder Mod-Name weit oben**: Dieses Plugin verursacht den Lag. Aktualisiere es, konfiguriere es sparsamer oder entferne es.

## Schnelle Stellschrauben

> [!TIP]
> Erstelle vor größeren Änderungen an der Konfiguration ein [Backup](/tutorials/gameserver/minecraft/create-backup).

### Sichtweite und Simulationsweite

Die beiden wirksamsten Einstellungen stehen in der Datei `server.properties`. Du findest sie im **Config-Editor** in der Gruppe **Welt**:

- **Sichtweite** (`view-distance`) bestimmt, wie viele Chunks der Server um jeden Spieler lädt und versendet. Weniger Chunks bedeuten deutlich weniger Last. Wie Du den Wert sinnvoll setzt, zeigt [View-Distance ändern](/tutorials/gameserver/minecraft/change-view-distance).
- **Simulationsweite** (`simulation-distance`) bestimmt, in welchem Umkreis Mobs, Redstone und Pflanzen aktiv berechnet werden. Eine niedrigere Simulationsweite spart oft am meisten Tickzeit. Wähle sie nicht größer als die Sichtweite. Details findest Du in [Simulation-Distance ändern](/tutorials/gameserver/minecraft/change-simulation-distance).

![Config-Editor, Suche „weite“, Karte „Welt“: die Felder „Sichtweite“ mit dem Wert 8 (1) und „Simulationsweite“ mit dem Wert 6 (2) sind markiert](images/02-sichtweite-simulationsweite.webp)

Läuft Dein Server, stoppt der Config-Editor ihn beim Speichern, denn Minecraft schreibt die `server.properties` beim Beenden neu. Lass **Neu starten** ausgewählt, damit er danach sofort wieder läuft.

Wie Du im Config-Editor arbeitest, zeigt [Config-Editor nutzen](/tutorials/gameserver/use-config-editor).

### Weitere Leistungswerte im Config-Editor

Läuft Dein Server mit Paper oder Purpur, findest Du im **Config-Editor** im **Expertenmodus** in der Gruppe **Netzwerk und Leistung** weitere Werte, die Last sparen:

| Einstellung | Wirkung |
| ----------- | ------- |
| **Aktive Tiere bis** | Weiter entfernte Tiere bewegen sich seltener |
| **Aktive Monster bis** | Weiter entfernte Monster bewegen sich seltener |
| **Monster-Limit** | Höchstzahl gleichzeitiger Monster pro Spieler |
| **Sichtweite für Kreaturen** | Wie weit Spieler Kreaturen und Gegenstände sehen. Weniger spart Leistung, Kreaturen tauchen dann später auf |
| **Chunk-Senderate** | Wie viele Chunks ein Spieler pro Sekunde bekommt. Höher lädt schneller und kostet Bandbreite |

![Config-Editor im Expertenmodus, Karte „Netzwerk und Leistung“: „Aktive Tiere bis“ mit 16 (1), „Aktive Monster bis“ mit 24 (2) und „Monster-Limit“ mit 50 (3) sind markiert](images/03-netzwerk-und-leistung.webp)

Ganz oben in derselben Gruppe wählst Du das **Java-Flag-Paket**. Läuft Dein Server mit Paper oder Purpur, sorgt **Aikar’s Flags** für weniger Ruckler. Wann Du welches Paket wählst und wie Du eigene Java-Parameter einträgst, zeigt [Java-Parameter festlegen](/tutorials/gameserver/minecraft/set-java-arguments).

Die Einstellung **Anti-Xray** in der Gruppe **Gameplay** versteckt Erze vor Xray-Mods und Texturpaketen, kostet aber etwas Leistung.

### Paper-Konfiguration

Läuft Dein Server mit Paper oder Purpur, kannst Du in der Datei `config/paper-world-defaults.yml` weitere Optimierungen vornehmen. Im **Config-Editor** öffnest Du sie im **Expertenmodus** unter **Dateien** als `paper-world-defaults.yml`. Alternativ verbindest Du Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection). Alle Einstellungen sind in der [offiziellen Paper-Dokumentation](https://docs.papermc.io/paper/reference/world-configuration) beschrieben, diese hier bringen nachweislich etwas:

![Datei paper-world-defaults.yml im Expertenmodus des Config-Editors mit max-entity-collisions: 4, optimize-explosions: true und redstone-implementation: ALTERNATE_CURRENT](images/04-paper-welten.webp)

| Einstellung | Standard | Wirkung |
| ----------- | -------- | ------- |
| `misc.redstone-implementation` | `VANILLA` | `ALTERNATE_CURRENT` berechnet Redstone deutlich effizienter |
| `environment.optimize-explosions` | `false` | `true` beschleunigt Explosionen (TNT, Creeper) durch gecachte Entity-Abfragen |
| `hopper.disable-move-event` | `false` | `true` deaktiviert das `InventoryMoveItemEvent` und entlastet Server mit vielen Hoppern |
| `collisions.max-entity-collisions` | `8` | Ein niedrigerer Wert (z.B. `4`) reduziert die Last bei großen Mob-Ansammlungen |

Die Änderungen greifen erst nach einem Neustart. Wähle beim Speichern im Config-Editor **Neu starten**. Hast Du die Datei per SFTP geändert, starte den Server danach neu.

> [!WARNING]
> Aktiviere `hopper.disable-move-event` nur, wenn keines Deiner Plugins auf dieses Event angewiesen ist (z.B. Schutz-Plugins, die Item-Bewegungen protokollieren).

## Die richtige Server-Software

Vanilla ist die mit Abstand langsamste Server-Software. **Paper** enthält hunderte Performance-Optimierungen und ist deshalb auf EmeraldHost-Servern standardmäßig vorinstalliert. **Purpur** baut auf Paper auf und bietet zusätzliche Konfigurationsmöglichkeiten.

Läuft Dein Server noch mit Vanilla und benötigst Du keine Mods, ist der Wechsel zu Paper die wirksamste einzelne Maßnahme. Erstelle vorher ein [Backup](/tutorials/gameserver/minecraft/create-backup).

Die Software wechselst Du über **Aktionen** → **Version ändern**: Wähle im Feld **Server Plattform** Paper aus. Lass in der Überprüfung **Nur Version ändern** ausgewählt, dann ändert sich die Version ohne Datenlöschung und Deine Welten bleiben erhalten. **Version ändern + Datenlöschung** löscht dagegen alle bestehenden Dateien und installiert den Server komplett neu. Dein Server wird beim Wechsel neu gestartet. Die einzelnen Schritte findest Du in [Version ändern](/tutorials/gameserver/minecraft/change-version).

![Dialog „Version ändern“, Schritt 1 von 5 „Server Plattform“: die Plattform Paper ist gewählt und markiert](images/05-server-plattform-paper.webp)

## Weitere Maßnahmen gegen Lag

Die häufigsten Lag-Quellen in der Praxis und was dagegen hilft:

- **Zu viele Entities**: Riesige Mob-Farmen, tausende Items am Boden oder lange Hopper-Ketten kosten viel Tickzeit. Begrenze die Größe von Farmen, sammle Item-Drops zeitnah auf und ersetze unnötige Hopper (z.B. durch Wassertransport).
- **Große Redstone-Anlagen**: Dauerhaft laufende Clocks und Maschinen ticken auch dann, wenn niemand sie benutzt. Baue Abschaltungen ein.
- **Weit verstreute Spieler**: Jeder Spieler lädt seinen eigenen Chunk-Bereich. Eine [Welt-Grenze](/tutorials/gameserver/minecraft/change-world-border) hält die Welt kompakt und verhindert, dass ständig neue Chunks generiert werden müssen.
- **Zu viele Plugins oder Mods**: Jedes Plugin kostet Leistung. Entferne, was Du nicht nutzt. Der spark-Report zeigt Dir, welche Plugins am meisten Zeit verbrauchen.

## Wenn der RAM dauerhaft voll ist

Zeigt `/spark health` dauerhaft eine fast volle RAM-Auslastung, hilft auch die beste Optimierung nicht mehr: Mehr Spieler, Plugins und Mods benötigen schlicht mehr Arbeitsspeicher. In diesem Fall gibst Du Deinem Server über **Ressourcen ändern** mehr Arbeitsspeicher, siehe [Ressourcen ändern](/tutorials/gameserver/change-resources).

Auch die [Metriken](/tutorials/gameserver/view-metrics) zeigen Dir, wann der Arbeitsspeicher am Limit war. Dort steht dann der Hinweis „Hier hilft mehr Arbeitsspeicher (RAM). Eine schnellere Klasse ändert daran nichts.“

## Tägliche Neustarts

Ein täglicher Neustart Deines Servers kann Speicherlecks (RAM-Leaks) beheben und die Performance stabil halten.

> [!NOTE]
> Seit EmeraldHost 2.0 kannst Du automatische Neustarts und Backups selbst in der Verwaltung unter **Geplante Aufgaben** einrichten, siehe [Geplante Aufgaben einrichten](/tutorials/gameserver/set-up-scheduled-tasks).
