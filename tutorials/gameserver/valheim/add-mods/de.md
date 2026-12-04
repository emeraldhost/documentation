---
slug: "mods-hinzufuegen"
language: "de"
title: "So fügst Du Mods zu Deinem Valheim Server hinzu"
description: "Mods auf einem Valheim Server hinzufügen"
tags: []
date: "2026-03-10"
visibility: "public"
updated: "2026-12-04"
cta: "gameserver"
product_keys: ["valheim"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Mods hinzufügen"
sort: 5
related: ["gameserver/valheim/download-savegame", "gameserver/valheim/install-bepinex", "gameserver/valheim/add-savegame", "gameserver/valheim/change-branch"]
---

Valheim Mods basieren auf dem **BepInEx**-Framework. Damit Dein Server Mods lädt, schaltest Du BepInEx im **Config-Editor** mit der Einstellung **BepInEx (Mod-Loader)** ein. Wie das geht, erfährst Du unter [BepInEx installieren](/tutorials/gameserver/valheim/install-bepinex). Ist die Einstellung aus, startet Dein Server ohne Mods.

> [!WARNING]
> Stoppe Deinen Server, bevor Du Mods hinzufügst. Nach einem Spielupdate können Mods inkompatibel sein und Abstürze verursachen.

1. **BepInEx einschalten**\
   Schalte im **Config-Editor** in der Kategorie **Mods** die Einstellung **BepInEx (Mod-Loader)** ein und starte Deinen Server einmal. Dabei installiert er BepInEx und legt den Ordner `/BepInEx/plugins/` an. Hast Du einen Server mit dem früheren Produkt **Valheim BepInEx**, überspringe diesen Schritt: Er startet immer mit BepInEx.

   ![Config-Editor, Karte „Mods“: die Einstellung „BepInEx (Mod-Loader)“ mit dem Schalter auf „An“ ist markiert](images/01-bepinex-einschalten.webp)

2. **Mods herunterladen**\
   Lade die gewünschten Mods von [Thunderstore](https://thunderstore.io/c/valheim/) oder [Nexus Mods](https://www.nexusmods.com/valheim) herunter.

3. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

4. **Mod-Dateien hochladen**\
   Entpacke den Mod und lade die `.dll`-Datei(en) per [SFTP](/tutorials/gameserver/establish-sftp-connection) oder über den **Datei-Browser** der Verwaltung in folgendes Verzeichnis hoch:

   ```text
   /BepInEx/plugins/
   ```

   > [!TIP]
   > **Beispiel**
   >
   > ```text
   > /BepInEx/plugins/
   > ├── ValheimPlus.dll
   > ├── EpicLoot.dll
   > └── BetterArchery.dll
   > ```

5. **Server starten**\
   Starte Deinen Server.

> [!IMPORTANT]
> Viele Mods müssen auch die Spieler selbst installieren. Ob das für einen Mod gilt, steht in der Regel auf seiner Seite bei Thunderstore oder Nexus Mods. Spieler installieren BepInEx und diese Mods dann ebenfalls in ihrem lokalen Valheim-Verzeichnis.

> [!NOTE]
> Einige Mods erstellen beim ersten Start automatisch Konfigurationsdateien unter `/BepInEx/config/`. Diese kannst Du anpassen, um die Mods nach Deinen Wünschen einzustellen. Dein Server ändert Deine Mods und ihre Konfigurationsdateien beim Start nicht.
