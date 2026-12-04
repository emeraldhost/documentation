---
slug: "bepinex-aktivieren"
language: "de"
title: "So aktivierst Du BepInEx auf Deinem V Rising Server"
description: "BepInEx im Config-Editor einschalten und Mods auf einem V Rising Server nutzen"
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
short_title: "BepInEx aktivieren"
redirect_from: ["gameserver/v-rising/bepinex-installieren", "gameserver/v-rising/install-bepinex"]
sort: 3
related: ["gameserver/v-rising/add-mods", "gameserver/v-rising/download-savegame", "gameserver/v-rising/add-savegame", "gameserver/v-rising/change-game-settings"]
---

**BepInEx** ist das Mod-Framework, auf dem Mods für V Rising aufbauen. Ohne BepInEx lädt Dein Server keine Mods.

Auf Deinem V Rising Server schaltest Du BepInEx im **Config-Editor** ein. Hochladen musst Du BepInEx dafür nicht: Ist die Einstellung an, installiert Dein Server das [BepInExPack V Rising](https://thunderstore.io/c/v-rising/p/BepInEx/BepInExPack_V_Rising/) bei jedem Start selbst oder aktualisiert es auf die Version, die wir bereitstellen, und startet mit BepInEx. Eine neuere Version, die Du selbst hochgeladen hast, behält er. Standardmäßig ist die Einstellung aus.

## BepInEx einschalten

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines V Rising Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellung einschalten**\
   Klicke links unter **Einstellungen** auf die Kategorie **Mods** und schalte **BepInEx (Mod-Loader)** ein.

   ![Config-Editor, Karte „Mods“: die Einstellung „BepInEx (Mod-Loader)“ mit dem Schalter auf „An“ ist markiert](images/01-bepinex-einschalten.webp)

3. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, wähle im Dialog **Änderungen speichern** unter **Beim Speichern** die Option **Neu starten** und bestätige mit **Stoppen, speichern und starten**. Ist Dein Server gestoppt, starte ihn anschließend.

> [!IMPORTANT]
> Der erste Start mit BepInEx dauert einige Minuten länger. BepInEx bereitet dabei einmalig seine Dateien für V Rising vor, erst danach startet der eigentliche Server.

Beim Start installiert Dein Server BepInEx und legt die Ordner `BepInEx/plugins` und `BepInEx/config` im Hauptverzeichnis an. Danach lädst Du Deine Mods als `.dll`-Dateien in den Ordner `BepInEx/plugins` hoch. Wie das geht, erfährst Du unter [Mods hinzufügen](/tutorials/gameserver/v-rising/add-mods).

> [!NOTE]
> Deine Mods in `BepInEx/plugins` und ihre Einstellungen in `BepInEx/config` bleiben bei jedem Start unverändert. Der Server aktualisiert nur BepInEx selbst, Deine Mods aktualisierst Du selbst.

## BepInEx ausschalten

Schaltest Du **BepInEx (Mod-Loader)** wieder aus, startet Dein Server nach dem nächsten Neustart ohne Mods. Die Dateien von BepInEx bleiben dabei auf dem Server, auch Deine Mods und ihre Einstellungen. Schaltest Du BepInEx später wieder ein, sind Deine Mods wieder aktiv.

Das gilt auch, wenn Du BepInEx früher selbst per SFTP hochgeladen hast: Ist die Einstellung aus, lädt Dein Server diese Dateien nicht. Entfernen musst Du sie nicht.

> [!TIP]
> Erstelle vor dem Ein- oder Ausschalten ein Backup Deines Spielstands (siehe [Savegame herunterladen](/tutorials/gameserver/v-rising/download-savegame)). Ein Spielstand, den Du mit Mods gespielt hast, verhält sich ohne diese Mods unter Umständen anders.

## Prüfen, ob BepInEx geladen wird

1. **Konsole öffnen**\
   Öffne die Konsole in der Verwaltung Deines Servers und starte den Server.

2. **Startmeldungen prüfen**\
   Beim Start erscheinen in der Konsole Meldungen von BepInEx. Sind alle Mods geladen, meldet BepInEx:

   ```text
   Chainloader startup complete
   ```

   Wird BepInEx geladen, legt es außerdem die Log-Datei `BepInEx/LogOutput.log` an.

> [!NOTE]
> Fehlt die Datei `BepInEx/LogOutput.log` nach einem Neustart, wurde BepInEx nicht geladen. Prüfe in diesem Fall im **Config-Editor**, ob **BepInEx (Mod-Loader)** eingeschaltet ist.

## Server mit dem früheren Produkt V Rising BepInEx

Hast Du noch einen Server mit dem früheren Produkt **V Rising BepInEx**, läuft er weiter und startet immer mit BepInEx. Dort musst Du nichts umstellen, Deine Mods lädst Du wie oben beschrieben in den Ordner `BepInEx/plugins` hoch.
