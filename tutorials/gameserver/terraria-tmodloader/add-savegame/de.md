---
slug: "savegame-hinzufuegen"
language: "de"
title: "So fügst Du ein Savegame zu Deinem Terraria tModLoader Server hinzu"
description: "Savegame auf einen Terraria tModLoader Server hochladen"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["terraria-tmodloader"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame hinzufügen"
sort: 5
related: ["gameserver/terraria-tmodloader/add-admin", "gameserver/terraria-tmodloader/add-mods", "gameserver/terraria-tmodloader/add-world", "gameserver/terraria-tmodloader/create-backup"]
---

Du kannst Dein lokales Savegame auf Deinen Server übertragen und dort weiterspielen. Das Savegame besteht aus den `.wld` und `.twld` Dateien.

> [!WARNING]
> Beim Hochladen wird ein bestehendes Savegame mit demselben Namen auf dem Server überschrieben. Erstelle vorher ein Backup, falls Du das aktuelle Savegame behalten möchtest.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Savegame hochladen**\
   Lade Deine `.wld` und `.twld` Dateien in folgendes Verzeichnis auf dem Server hoch:

   ```text
   /saves/Worlds/
   ```

4. **Welt auswählen**\
   Öffne in der Verwaltung den **Config-Editor** und trage im Bereich **Welt** im Feld **Weltname** den Dateinamen Deiner Welt ohne `.wld` ein. Erlaubt sind bis zu 20 Zeichen aus Buchstaben, Ziffern, `_` und `-`. Heißt Deine Datei anders, benenne die `.wld` und die `.twld` Datei vor dem Hochladen gleich um. Speichere die Einstellung.

5. **Server starten**\
   Starte Deinen Server. Dein Savegame wird nun geladen.

> [!TIP]
> Dein lokales Savegame findest Du auf Deinem PC unter `%USERPROFILE%\Documents\My Games\Terraria\tModLoader\Worlds\`.
