---
slug: "savegame-hinzufuegen"
language: "de"
title: "So fügst Du ein Savegame zu Deinem Necesse Server hinzu"
description: "Savegame auf einem Necesse Server hinzufügen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["necesse"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame hinzufügen"
sort: 5
related: ["gameserver/necesse/add-admin", "gameserver/necesse/add-mods", "gameserver/necesse/create-backup", "gameserver/necesse/download-savegame"]
---

Eine Necesse-Welt ist **eine einzige `.zip`-Datei**, die nach dem Weltnamen benannt ist – zum Beispiel `Meine_Welt.zip`. Dein Server lädt beim Start immer die Welt `Save1`, also die Datei `Save1.zip`. Diesen Namen kannst Du in der Verwaltung nicht ändern. Damit Dein Server Deine Welt lädt, lädst Du sie deshalb unter dem Namen `Save1.zip` hoch.

> [!TIP]
> Erstelle vor dem Hochladen ein [Backup](/tutorials/gameserver/necesse/create-backup) Deiner bisherigen Server-Welt, falls Du später zurückwechseln möchtest.

## Lokale Welt finden

1. **Savegame-Ordner öffnen**\
   Drücke `Windows-Taste + R`, gib folgenden Pfad ein und bestätige mit Enter:

   ```text
   %appdata%\Necesse\saves\worlds
   ```

2. **Welt-Datei auswählen**\
   In diesem Ordner liegt jede Welt als eigene `.zip`-Datei. Wähle die Datei der Welt aus, die Du übertragen möchtest.

   > [!NOTE]
   > Entpacke die Datei **nicht**. Necesse erwartet die Welt als gepacktes Archiv.

## Welt hochladen

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung. Solange der Server läuft, schreibt er selbst in die Welt-Datei.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Verzeichnis öffnen**\
   Wechsle in folgendes Verzeichnis:

   ```text
   /saves/worlds/
   ```

   > [!NOTE]
   > Existiert der Ordner noch nicht, starte den Server einmal, damit die Ordnerstruktur angelegt wird. Stoppe ihn anschließend wieder, bevor Du die Datei hochlädst. Liegen die vorhandenen Welten Deines Servers direkt in `/saves/`, nutze diesen bereits vorhandenen Ordner statt `/saves/worlds/`.

4. **Bisherige Welt sichern**\
   Lade die vorhandene Datei `Save1.zip` auf Deinen PC herunter oder benenne sie um, zum Beispiel in `Save1_alt.zip`. Sie wird im nächsten Schritt sonst überschrieben.

5. **Welt-Datei hochladen**\
   Benenne Deine `.zip`-Datei auf Deinem PC in `Save1.zip` um und lade sie in dieses Verzeichnis hoch.

6. **Server starten**\
   Starte Deinen Server. Beim Start wird jetzt Deine hochgeladene Welt geladen.

> [!CAUTION]
> **Groß- und Kleinschreibung beachten**\
> Dein Server läuft unter Linux und unterscheidet zwischen Groß- und Kleinschreibung. `Save1.zip` und `save1.zip` sind zwei verschiedene Dateien. Heißt Deine Datei nicht exakt `Save1.zip`, legt der Server stattdessen eine **neue, leere Welt** unter dem Namen `Save1` an.

> [!WARNING]
> Der Weltname wird beim Start als Startparameter übergeben. Ein abweichender Eintrag in der `/cfg/server.cfg` bleibt deshalb wirkungslos.

> [!NOTE]
> **Welt-Einstellungen anpassen**\
> Die Einstellungen einer Welt (Datei `worldSettings.cfg`) liegen **innerhalb** der `.zip`-Datei. Möchtest Du sie ändern, lade die Datei herunter, entpacke sie, bearbeite `worldSettings.cfg` und packe den Inhalt anschließend wieder in ein `.zip`-Archiv mit demselben Namen und derselben Struktur.

> [!TIP]
> Eine umbenannte Welt-Datei wie `Save1_alt.zip` bleibt im Ordner liegen, wird aber nicht geladen. Möchtest Du später zu ihr zurückwechseln, benennst Du sie bei gestopptem Server wieder in `Save1.zip` um.
