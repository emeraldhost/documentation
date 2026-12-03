---
slug: "savegame-hinzufuegen"
language: "de"
title: "So fügst Du ein Savegame zu Deinem The Forest Server hinzu"
description: "Savegame auf einem The Forest Server hinzufügen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["the-forest"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame hinzufügen"
sort: 4
related: ["gameserver/the-forest/add-admin", "gameserver/the-forest/create-backup", "gameserver/the-forest/download-savegame", "gameserver/the-forest/join-server"]
---

The Forest kennt **keinen Weltnamen**, sondern fünf feste **Save-Slots** (`1` bis `5`). Ein Spielstand ist dabei immer ein kompletter Ordner mit dem Namen `Slot1` bis `Slot5` – keine einzelne Datei. Du lädst diesen Ordner mit allen enthaltenen Dateien auf Deinen Server und stellst anschließend ein, welcher Slot geladen werden soll.

> [!TIP]
> Erstelle vor dem Hochladen ein [Backup](/tutorials/gameserver/the-forest/create-backup) Deines bisherigen Server-Spielstands, falls Du später zurückwechseln möchtest.

## Lokalen Spielstand finden

1. **Savegame-Ordner öffnen**\
   Drücke `Windows-Taste + R`, gib folgenden Pfad ein und bestätige mit Enter:

   ```text
   %userprofile%\AppData\LocalLow\SKS\TheForest
   ```

2. **Richtigen Unterordner wählen**\
   Öffne den Ordner, dessen Name aus einer langen Zahlenfolge besteht – das ist Deine SteamID64. Wechsle darin in den Ordner `Multiplayer`.

   > [!NOTE]
   > `Multiplayer` enthält die Welten, in denen Du selbst Host warst, `SinglePlayer` Deine Einzelspieler-Welten. Für einen Dedicated Server verwendest Du einen Spielstand aus `Multiplayer`.

3. **Slot-Ordner auswählen**\
   Darin liegen die Ordner `Slot1` bis `Slot5`. Wähle den Ordner des Spielstands, den Du übertragen möchtest – Du benötigst den **kompletten Ordner** samt Inhalt.

## Spielstand in der Verwaltung hochladen

1. **Spielstand packen**\
   Packe den Slot-Ordner, z.B. `Slot1`, mit allen enthaltenen Dateien in eine `.zip`.

2. **Welten öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Welten**.

3. **Hochladen**\
   Klicke oben auf **Hochladen**, wähle Deine `.zip` aus und klicke auf **Hochladen**. Ist der Slot schon belegt oder passt der Name nicht, wählst Du **Ersetzen** oder gibst unter **Neuer Name** eine freie Slot-Nummer von `1` bis `5` ein.

4. **Spielstand aktivieren**\
   Wähle im Menü (**…**) des hochgeladenen Spielstands **Als Standard festlegen** oder **Jetzt wechseln**. Die Verwaltung trägt den Slot dann im **Config-Editor** im Feld **Spielstand-Slot** ein.

Prüfe danach im **Config-Editor** in der Kategorie **Spielstand und Welt**, dass **Beim Start** auf **Spielstand fortsetzen** steht. Mehr zur Seite **Welten** erfährst Du unter [Welten verwalten](/tutorials/gameserver/manage-worlds).

## Savegame per SFTP hochladen

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung. Solange der Server läuft, schreibt er selbst in die Spielstandsdateien.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Verzeichnis öffnen**\
   Wechsle in folgendes Verzeichnis:

   ```text
   /TheForestDedicatedServer_Data/Multiplayer/
   ```

   > [!NOTE]
   > Existiert der Ordner noch nicht, starte den Server einmal, damit die Ordnerstruktur angelegt wird. Stoppe ihn anschließend wieder, bevor Du die Dateien hochlädst.

4. **Slot-Ordner hochladen**\
   Lade den kompletten Ordner `Slot1` (bzw. `Slot2` bis `Slot5`) mit allen enthaltenen Dateien in dieses Verzeichnis hoch. Ist dort bereits ein Ordner mit demselben Namen vorhanden, lösche ihn vorher oder benenne Deinen hochgeladenen Ordner auf eine freie Slot-Nummer um.

5. **Slot im Config-Editor wählen**\
   Öffne die **Verwaltung**, wechsle zum **Config-Editor** und wähle in der Kategorie **Spielstand und Welt** im Feld **Spielstand-Slot** den Slot, den Du hochgeladen hast, z.B. **Slot 1** für den Ordner `Slot1`.

6. **Beim Start auf Spielstand fortsetzen stellen**\
   Stelle in derselben Kategorie das Feld **Beim Start** auf **Spielstand fortsetzen**.

7. **Server starten**\
   Speichere alle Änderungen und starte Deinen Server. Beim Start wird jetzt Dein hochgeladener Spielstand geladen.

> [!IMPORTANT]
> **Beim Start** muss auf **Spielstand fortsetzen** stehen. Steht dort **Neues Spiel beginnen**, erzeugt der Server bei jedem Start eine frische Welt und Dein Fortschritt wird nicht gespeichert – Dein hochgeladener Spielstand wäre damit verloren.

> [!WARNING]
> Einige Werte in der `config.cfg` werden beim Serverstart aus den Feldern der Verwaltung neu geschrieben – darunter `initType`, `serverName`, `serverPassword`, `serverPasswordAdmin`, `serverPlayers`, `difficulty`, `enableVAC`, die Ports und `serverSteamAccount`. Ändere diese Werte deshalb ausschließlich im **Config-Editor**. Auch den Wert `slot` stellst Du am einfachsten dort im Feld **Spielstand-Slot** ein.

> [!CAUTION]
> **Steam-Server-Token nicht vergessen**\
> Ohne gültiges Steam Game Server Login Token (GSLT) läuft Dein Server anonym – dann kann es passieren, dass Spielerdaten und Spielstände nicht korrekt gespeichert werden. Erstelle Dir unter [steamcommunity.com/dev/managegameservers](https://steamcommunity.com/dev/managegameservers) ein Token mit der **App ID 242760** und trage es in der Verwaltung im **Config-Editor** in der Kategorie **Server und Leistung** im Feld **Steam-Server-Token** ein.

> [!NOTE]
> Der Server speichert automatisch. Wie oft, stellst Du im **Config-Editor** in der Kategorie **Spielstand und Welt** im Feld **Automatisch speichern alle** ein – in Minuten, von `15` bis `60`. In der `config.cfg` steht der Wert als `serverAutoSaveInterval`.
