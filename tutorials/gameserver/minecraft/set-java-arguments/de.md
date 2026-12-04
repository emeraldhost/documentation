---
slug: "java-parameter-festlegen"
language: "de"
title: "So legst Du Java-Parameter für Deinen Minecraft Java Edition Server fest"
description: "Java-Flag-Paket wählen und eigene Java- und Server-Parameter für einen Minecraft Java Edition Server im Config-Editor eintragen"
tags: []
date: "2026-12-04"
visibility: "public"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Java-Parameter festlegen"
sort: 33
related: ["gameserver/minecraft/improve-performance", "gameserver/minecraft/fix-server-crashes", "gameserver/minecraft/change-modpack", "gameserver/minecraft/install-mods"]
---

Dein Minecraft Server läuft mit Java. Mit welchen Parametern Java startet, legst Du im **Config-Editor** fest: Du wählst ein fertiges **Java-Flag-Paket** und trägst bei Bedarf eigene **Java-Parameter** und **Server-Parameter** ein. Den Startbefehl musst Du dafür nicht selbst schreiben.

> [!TIP]
> Für die meisten Server reicht es, das passende Java-Flag-Paket zu wählen. Eigene Parameter brauchst Du nur, wenn eine Mod, ein Modpack oder ein Plugin sie ausdrücklich verlangt.

## Java-Flag-Paket wählen

Ein Java-Flag-Paket ist eine fertige Sammlung von Java-Flags, die vor allem die Speicherbereinigung von Java abstimmt. Das sorgt für weniger Ruckler.

| Paket | Wann Du es wählst |
| ----- | ----------------- |
| **Keine** | Java startet ohne zusätzliches Paket. Das ist die Voreinstellung. |
| **Aikar’s Flags** | Dein Server läuft mit Paper, Purpur oder einer ähnlichen Server-Software. |
| **Velocity Flags** | Dein Server läuft als Velocity-Proxy. |

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Minecraft Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Paket wählen**\
   Klicke links unter **Einstellungen** auf die Kategorie **Netzwerk und Leistung** oder suche nach „Java-Flag-Paket“. Wähle bei **Java-Flag-Paket** das passende Paket aus.

   ![Config-Editor, Suche „Java-Flag-Paket“, Karte „Netzwerk und Leistung“: die Einstellung „Java-Flag-Paket“ mit dem gewählten Paket „Aikar’s Flags“ ist markiert](images/01-java-flag-paket.webp)

3. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, wähle im Dialog **Änderungen speichern** unter **Beim Speichern** die Option **Neu starten** und bestätige mit **Stoppen, speichern und starten**. Ist Dein Server gestoppt, gilt das Paket beim nächsten Start.

> [!NOTE]
> Trage die Flags eines Pakets nicht zusätzlich als eigene Java-Parameter ein. Doppelte Flags bringen nichts, widersprüchliche Flags können den Start verhindern.

## Eigene Java- und Server-Parameter eintragen

Die beiden Einstellungen findest Du nur im **Expertenmodus**, in der Kategorie **Server-Software**:

| Einstellung | Was sie macht |
| ----------- | ------------- |
| **Zusätzliche Java-Parameter** | Werden beim Start vor `-jar` an Java übergeben, z.B. `-Dfml.readTimeout=180`, damit Spieler bei einem großen Forge-Modpack beim Beitreten nicht in eine Zeitüberschreitung laufen. |
| **Zusätzliche Server-Parameter** | Werden beim Start nach `nogui` an den Server selbst übergeben, z.B. `--forceUpgrade`, das Vanilla und Paper die Welt beim Start auf die aktuelle Minecraft-Version umwandeln lässt. Weil das bei jedem Start passiert, entfernst Du so einen Parameter nach dem Umwandeln wieder. |

1. **Expertenmodus einschalten**\
   Öffne den **Config-Editor** und klicke oben auf **Expertenmodus**. Wie die beiden Modi funktionieren, zeigt [Config-Editor nutzen](/tutorials/gameserver/use-config-editor).

2. **Parameter eintragen**\
   Klicke links unter **Einstellungen** auf die Kategorie **Server-Software**. Trage Deine Parameter bei **Zusätzliche Java-Parameter** bzw. **Zusätzliche Server-Parameter** ein. Mehrere Parameter trennst Du mit Leerzeichen, ohne Anführungszeichen. In jedes Feld passen bis zu 1024 Zeichen.

   ![Config-Editor im Expertenmodus, Karte „Server-Software“: „Zusätzliche Java-Parameter“ mit dem Wert -Dfml.readTimeout=180 (1) und „Zusätzliche Server-Parameter“ (2) sind markiert](images/02-zusaetzliche-parameter.webp)

3. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern** und wähle bei laufendem Server **Neu starten**. Die Parameter gelten ab dem nächsten Start.

Jeder Parameter wird genau so übergeben, wie Du ihn einträgst. Zeichen wie `"`, `$` oder `;` haben keine besondere Bedeutung, sondern landen als Teil des Parameters bei Java. Brauchst Du einen Wert mit Leerzeichen, schreibst Du die Parameter in eine Textdatei im Server-Ordner und trägst bei **Zusätzliche Java-Parameter** `@` und den Dateinamen ein, z.B. `@meine-args.txt`. Solche Dateien versteht Java erst ab Version 9.

Willst Du einen Parameter wieder loswerden, löschst Du ihn aus dem Feld, speicherst und startest den Server neu.

## Argument-Dateien aus Modpacks

Manche Modpacks bringen ihre Java-Parameter in einer eigenen Datei im Server-Ordner mit. Liegt eine dieser Dateien im Hauptordner Deines Servers, verwendet Dein Server sie beim Start automatisch, in dieser Reihenfolge:

1. `java9args.txt` (z.B. bei GT New Horizons)
2. `user_jvm_args.txt` (bei Forge-Servern)
3. `jvm_args.txt`

Du musst dafür nichts einstellen. Deine **Zusätzlichen Java-Parameter** kommen nach diesen Dateien hinzu. Bearbeiten kannst Du die Dateien im **Datei-Browser** oder per [SFTP](/tutorials/gameserver/establish-sftp-connection). Soll eine Datei nicht mehr verwendet werden, benenne sie um oder lösche sie. Verknüpfungen (symbolische Links) auf eine solche Datei werden nicht verwendet.

## Fehlerbehebung

- **Der Server startet nach der Änderung nicht mehr**\
  Ein falsch geschriebener oder unbekannter Parameter verhindert den Start. In der Konsole steht dann z.B. `Unrecognized option`, `Unrecognized VM option` oder `Error: Could not create the Java Virtual Machine.`. Entferne den zuletzt eingetragenen Parameter wieder, speichere und starte den Server neu. Stammt der Fehler aus einer Argument-Datei, korrigiere oder entferne die Zeile dort.

- **Mehr Arbeitsspeicher lässt sich so nicht einstellen**\
  Wie viel Arbeitsspeicher Java bekommt, richtet sich immer nach dem gebuchten RAM Deines Servers. Ein eigenes `-Xmx` in den Java-Parametern oder in einer Argument-Datei wird davon überschrieben. Wie viel Prozent des RAM Java nutzen darf, stellst Du im **Expertenmodus** in der Kategorie **Server-Software** bei **Arbeitsspeicher für Java** ein. Brauchst Du mehr, erhöhst Du den RAM über **Ressourcen ändern**, siehe [Ressourcen ändern](/tutorials/gameserver/change-resources).

- **Ein Parameter kommt nicht so an, wie Du ihn eingetragen hast**\
  Prüfe, ob Du Anführungszeichen gesetzt hast. Sie werden nicht entfernt, sondern als Teil des Parameters übergeben. Trage den Parameter ohne Anführungszeichen ein oder nutze für Werte mit Leerzeichen eine Argument-Datei.

- **Der Server läuft, aber ruckelt**\
  Prüfe, ob das gewählte Java-Flag-Paket zu Deiner Server-Software passt. Weitere Stellschrauben findest Du unter [Performance verbessern](/tutorials/gameserver/minecraft/improve-performance).

> [!TIP]
> Erstelle vor größeren Änderungen ein [Backup](/tutorials/gameserver/minecraft/create-backup), vor allem bevor Du Server-Parameter wie `--forceUpgrade` nutzt, die Deine Welt umwandeln.
