---
slug: "savegame-hinzufuegen"
language: "de"
title: "So fügst Du ein Savegame zu Deinem Sons Of The Forest Server hinzu"
description: "Savegame auf einem Sons Of The Forest Server hinzufügen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["sons-of-the-forest"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame hinzufügen"
sort: 4
related: ["gameserver/sons-of-the-forest/add-admin", "gameserver/sons-of-the-forest/create-backup", "gameserver/sons-of-the-forest/download-savegame", "gameserver/sons-of-the-forest/join-server"]
---

Du kannst einen lokalen Spielstand auf Deinen Server übertragen, um mit einer bestehenden Welt weiterzuspielen.

> [!WARNING]
> Sons Of The Forest speichert Spielerdaten wie Inventar, Position und Kleidung **nicht** im Welt-Savegame. Nach dem Import bleiben Deine Bauwerke und der Weltzustand erhalten, alle Spieler starten aber mit einem neuen Charakter.

## Lokales Savegame finden

1. **Savegame-Ordner öffnen**\
   Drücke `Windows-Taste + R`, gib folgenden Pfad ein und bestätige mit Enter:

   ```text
   %userprofile%\AppData\LocalLow\Endnight\SonsOfTheForest\Saves
   ```

2. **Richtigen Unterordner wählen**\
   Öffne den Ordner mit Deiner SteamID64 und darin den Ordner `Multiplayer`. Er enthält alle Welten, in denen Du selbst der Host warst.

   > [!NOTE]
   > `MultiplayerClient` enthält Welten, in denen Du nur Gast warst, `Singleplayer` Deine Einzelspieler-Welten. Für einen Dedicated Server benötigst Du einen Spielstand aus `Multiplayer`.

3. **Spielstand identifizieren**\
   Jeder Spielstand ist ein eigener Ordner mit einer zufälligen Nummer als Namen (z.B. `1833122971`). Darin liegen mehrere Dateien – unter anderem verschiedene `.json`-Dateien und eine `SaveData.zip` –, die alle zusammengehören.

## Savegame hochladen und anwenden

Auf Deinem Server liegt jeder Spielstand in einem nummerierten Slot von `1` bis `30`. Der Ordner eines Slots heißt wie die Slot-Nummer mit führenden Nullen auf zehn Stellen, Slot `2` liegt also im Ordner `0000000002`.

### In der Verwaltung hochladen

1. **Spielstand packen**\
   Packe den Ordner Deines Spielstands mit allen enthaltenen Dateien in eine `.zip`. Benennst Du den Ordner vorher in eine zehnstellige Slot-Nummer wie `0000000002` um, übernimmt die Verwaltung diesen Slot.

2. **Welten öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Welten**.

3. **Hochladen**\
   Klicke oben auf **Hochladen**, wähle Deine `.zip` aus und klicke auf **Hochladen**. Passt der Ordnername nicht als Slot, z.B. bei `1833122971`, fragt Dich der Dialog nach einem anderen Namen. Gib dann eine freie Slot-Nummer von `1` bis `30` ein.

4. **Spielstand aktivieren**\
   Wähle im Menü (**…**) des hochgeladenen Spielstands **Als Standard festlegen** oder **Jetzt wechseln**. Die Verwaltung trägt die Slot-Nummer dann im **Config-Editor** im Feld **Spielstand-Slot** ein.

Mehr zur Seite **Welten** erfährst Du unter [Welten verwalten](/tutorials/gameserver/manage-worlds).

### Per SFTP hochladen

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Ordner umbenennen**\
   Benenne den Spielstand-Ordner in eine zehnstellige Zahl mit führenden Nullen um. Diese Zahl ist später Dein Save-Slot und muss zwischen `1` und `30` liegen.

   > [!TIP]
   > **Beispiel**
   >
   > ```text
   > 0000000002
   > ```

4. **Spielstand hochladen**\
   Lade den kompletten Ordner mit allen enthaltenen Dateien in folgendes Verzeichnis hoch:

   ```text
   /serverconfig/Saves/DedicatedServer/Multiplayer/
   ```

5. **Save-Slot eintragen**\
   Öffne in der Verwaltung den **Config-Editor**. Trage in der Kategorie **Welt und Spielstand** im Feld **Spielstand-Slot** die Nummer des Ordners ohne führende Nullen ein (`0000000002` entspricht also `2`) und stelle **Spielstand beim Start** auf **Fortsetzen**.

6. **Server starten**\
   Speichere die Einstellungen und starte Deinen Server.

> [!IMPORTANT]
> **Spielstand beim Start** muss auf **Fortsetzen** stehen. Steht dort **Neu anlegen**, wird der Slot beim nächsten Serverstart mit einer frisch generierten Welt überschrieben und Dein hochgeladener Spielstand ist verloren.

> [!NOTE]
> Die Einstellungen stehen in der Datei `/serverconfig/dedicatedserver.cfg` als `SaveSlot` und `SaveMode`. Der Config-Editor schreibt sie dort hinein, Du musst die Datei also nicht selbst bearbeiten.

> [!WARNING]
> Existiert der Ordner `/serverconfig/Saves/DedicatedServer/Multiplayer/` noch nicht, starte den Server einmal, damit die Ordnerstruktur automatisch angelegt wird. Stoppe den Server anschließend wieder, bevor Du die Dateien hochlädst.

> [!TIP]
> Erstelle vor dem Hochladen ein [Backup](/tutorials/gameserver/sons-of-the-forest/create-backup) Deines bisherigen Server-Savegames, falls Du später zurückwechseln möchtest.
