---
slug: "savegame-hinzufuegen"
language: "de"
title: "So fügst Du ein Savegame zu Deinem ARK Survival Evolved Server hinzu"
description: "Savegame auf einen ARK Survival Evolved Server hochladen"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["ark-survival-evolved"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame hinzufügen"
sort: 5
related: ["gameserver/ark-survival-evolved/add-admin", "gameserver/ark-survival-evolved/add-mods", "gameserver/ark-survival-evolved/create-backup", "gameserver/ark-survival-evolved/download-savegame"]
---

Du kannst Dein lokales Savegame auf Deinen Server übertragen und dort weiterspielen.

## So findest Du Dein Savegame

Die ARK-Savegames findest Du auf Deinem PC unter:

```text
<Steam>\steamapps\common\ARK\ShooterGame\Saved\SavedArksLocal\
```

## So lädst Du das Savegame hoch

> [!WARNING]
> Stoppe Deinen Server bevor Du Dateien hochlädst, da diese sonst vom Server überschrieben werden.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Savegame hochladen**\
   Lade Deine Savegame-Dateien in folgendes Verzeichnis auf dem Server hoch:

   ```text
   /ShooterGame/Saved/SavedArks/
   ```

> [!WARNING]
> Bestehende Dateien im Zielverzeichnis werden überschrieben. Erstelle vorher ein Backup, falls Du die aktuelle Welt behalten möchtest.

4. **Server starten**\
   Starte Deinen Server. Dein Savegame wird nun geladen.

> [!NOTE]
> Pro Karte gibt es einen Spielstand. Der Server lädt die Datei, die zur Karte passt, die Du im **Config-Editor** im Feld **Karte** gewählt hast, z.B. `TheIsland.ark` für The Island. Spieler- und Stammesdaten (`.arkprofile` und `.arktribe`) gelten für alle Karten.
