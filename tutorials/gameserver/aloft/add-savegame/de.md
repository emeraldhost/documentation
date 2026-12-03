---
slug: "savegame-hinzufuegen"
language: "de"
title: "So fügst Du ein Savegame zu Deinem Aloft Server hinzu"
description: "Savegame auf einen Aloft Server hochladen"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["aloft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Savegame hinzufügen"
sort: 7
related: ["gameserver/aloft/activate-private-islands", "gameserver/aloft/add-admin", "gameserver/aloft/change-number-of-islands", "gameserver/aloft/change-server-name"]
---

Du kannst Dein lokales Savegame auf Deinen Server übertragen und dort weiterspielen. Eine Welt ist in Aloft ein Ordner, dessen Name mit `w_` beginnt.

## So findest Du Dein Savegame

Die Aloft-Savegames findest Du auf Deinem PC unter:

```text
%USERPROFILE%\AppData\LocalLow\Astrolabe Interactive\Aloft\
```

Öffne dort den Ordner `Data` mit der höchsten Nummer (z.B. `Data06`) und darin den Ordner `Saves`. Jede Welt liegt in einem eigenen Ordner `w_<Weltname>`.

## So lädst Du das Savegame hoch

> [!WARNING]
> Stoppe Deinen Server bevor Du Dateien hochlädst, da diese sonst vom Server überschrieben werden.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

3. **Zielordner öffnen**\
   Wechsle in folgendes Verzeichnis. Liegen dort mehrere Ordner `Data` mit einer Nummer, nimm den mit der höchsten Nummer:

   ```text
   /.wine/drive_c/users/container/AppData/LocalLow/Astrolabe Interactive/Aloft/Data06/Saves/
   ```

4. **Savegame hochladen**\
   Dein Server lädt immer die Welt im Ordner `w_Aloft`. Benenne den bisherigen Ordner `w_Aloft` um oder lösche ihn, lade Deinen Weltordner hoch und benenne ihn in `w_Aloft` um.

> [!WARNING]
> Bestehende Dateien im Zielverzeichnis werden überschrieben. Erstelle vorher ein Backup, falls Du die aktuelle Welt behalten möchtest.

5. **Server starten**\
   Starte Deinen Server. Dein Savegame wird nun geladen.

> [!NOTE]
> Findet Dein Server beim Start keinen Ordner `w_Aloft`, legt er eine neue Welt an. Prüfe in diesem Fall den Ordnernamen.
