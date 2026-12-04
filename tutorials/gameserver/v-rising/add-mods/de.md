---
slug: "mods-hinzufuegen"
language: "de"
title: "So fügst Du Mods zu Deinem V Rising Server hinzu"
description: "Mods auf einem V Rising Server hinzufügen"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-04"
cta: "gameserver"
product_keys: ["v-rising"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Mods hinzufügen"
sort: 5
related: ["gameserver/v-rising/add-admin", "gameserver/v-rising/download-savegame", "gameserver/v-rising/install-bepinex", "gameserver/v-rising/add-savegame"]
---

Mods für V Rising basieren auf dem Mod-Framework **BepInEx**. Damit Dein Server Mods lädt, schaltest Du BepInEx im **Config-Editor** mit der Einstellung **BepInEx (Mod-Loader)** ein. Wie das geht, erfährst Du unter [BepInEx installieren](/tutorials/gameserver/v-rising/install-bepinex). Ist die Einstellung aus, startet Dein Server ohne Mods.

> [!WARNING]
> Stoppe Deinen Server, bevor Du Mods hinzufügst. Nach einem Spielupdate können Mods inkompatibel sein und Abstürze verursachen.

1. **BepInEx einschalten**\
   Schalte im **Config-Editor** in der Kategorie **Mods** die Einstellung **BepInEx (Mod-Loader)** ein und starte Deinen Server einmal. Dabei installiert er BepInEx und legt den Ordner `BepInEx/plugins` an. Dieser erste Start dauert einige Minuten länger. Hast Du einen Server mit dem früheren Produkt **V Rising BepInEx**, überspringe diesen Schritt: Er startet immer mit BepInEx.

   ![Config-Editor, Karte „Mods“: die Einstellung „BepInEx (Mod-Loader)“ mit dem Schalter auf „An“ ist markiert](images/01-bepinex-einschalten.webp)

2. **Mods herunterladen**\
   Lade die gewünschten Mods zum Beispiel von [Thunderstore](https://thunderstore.io/c/v-rising/) oder [Nexus Mods](https://www.nexusmods.com/vrising) herunter.

3. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

4. **Mod-Dateien hochladen**\
   Entpacke den Mod und lade die `.dll`-Datei(en) per [SFTP](/tutorials/gameserver/establish-sftp-connection) oder über den **Datei-Browser** der Verwaltung in folgendes Verzeichnis hoch:

   ```text
   BepInEx/plugins/
   ```

5. **Server starten**\
   Starte Deinen Server.

> [!IMPORTANT]
> Manche Mods brauchen zusätzlich eine Installation bei den Spielern, andere laufen nur auf dem Server. Was für einen Mod gilt, steht in der Regel auf seiner Seite bei Thunderstore oder Nexus Mods.

> [!NOTE]
> Einige Mods erstellen beim ersten Start automatisch Konfigurationsdateien unter `BepInEx/config`. Diese kannst Du anpassen, um die Mods nach Deinen Wünschen einzustellen. Dein Server ändert Deine Mods und ihre Konfigurationsdateien beim Start nicht.
