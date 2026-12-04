---
slug: "bepinex-aktivieren"
language: "de"
title: "So aktivierst Du BepInEx auf Deinem Valheim Server"
description: "BepInEx im Config-Editor einschalten und Mods auf einem Valheim Server nutzen"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-04"
cta: "gameserver"
product_keys: ["valheim"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "BepInEx aktivieren"
redirect_from: ["gameserver/valheim/bepinex-installieren", "gameserver/valheim/install-bepinex"]
sort: 3
related: ["gameserver/valheim/add-admin", "gameserver/valheim/download-savegame", "gameserver/valheim/add-mods", "gameserver/valheim/add-savegame"]
---

**BepInEx** ist das Mod-Framework für Valheim. Ohne BepInEx lädt Dein Server keine Mods.

Auf Deinem Valheim Server schaltest Du BepInEx im **Config-Editor** ein. Hochladen musst Du BepInEx dafür nicht: Ist die Einstellung an, installiert Dein Server BepInEx bei jedem Start selbst oder aktualisiert es auf die Version, die wir bereitstellen, und startet mit BepInEx. Eine neuere Version, die Du selbst hochgeladen hast, behält er. Standardmäßig ist die Einstellung aus.

## BepInEx einschalten

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Valheim Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellung einschalten**\
   Klicke links unter **Einstellungen** auf die Kategorie **Mods** und schalte **BepInEx (Mod-Loader)** ein.

   ![Config-Editor, Karte „Mods“: die Einstellung „BepInEx (Mod-Loader)“ mit dem Schalter auf „An“ ist markiert](images/01-bepinex-einschalten.webp)

3. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, wähle im Dialog **Änderungen speichern** unter **Beim Speichern** die Option **Neu starten** und bestätige mit **Stoppen, speichern und starten**. Ist Dein Server gestoppt, starte ihn anschließend.

Beim Start installiert Dein Server BepInEx und legt die Ordner `/BepInEx/plugins/` und `/BepInEx/config/` an. Danach lädst Du Deine Mods als `.dll`-Dateien in den Ordner `/BepInEx/plugins/` hoch. Wie das geht, erfährst Du unter [Mods hinzufügen](/tutorials/gameserver/valheim/add-mods).

> [!NOTE]
> Deine Mods in `/BepInEx/plugins/` und ihre Einstellungen in `/BepInEx/config/` bleiben bei jedem Start unverändert. Der Server aktualisiert nur BepInEx selbst, Deine Mods aktualisierst Du selbst.

## BepInEx ausschalten

Schaltest Du **BepInEx (Mod-Loader)** wieder aus, startet Dein Server nach dem nächsten Neustart ohne Mods. Die Dateien von BepInEx bleiben dabei auf dem Server, auch Deine Mods und ihre Einstellungen. Schaltest Du BepInEx später wieder ein, sind Deine Mods wieder aktiv.

> [!TIP]
> Erstelle vor dem Ein- oder Ausschalten ein Backup Deiner Welt (siehe [Savegame herunterladen](/tutorials/gameserver/valheim/download-savegame)). Eine Welt, die Du mit Mods gespielt hast, verhält sich ohne diese Mods unter Umständen anders.

## Prüfen, ob BepInEx geladen wird

1. **Konsole öffnen**\
   Öffne die Konsole in der Verwaltung Deines Servers und starte den Server.

2. **Startmeldungen prüfen**\
   Beim Start erscheinen in der Konsole Meldungen von BepInEx. Wird BepInEx geladen, legt es außerdem die Log-Datei `/BepInEx/LogOutput.log` an. Darin steht für jeden geladenen Mod eine Zeile wie:

   ```text
   [Info   :   BepInEx] Loading [BeispielMod 1.0.0]
   ```

> [!NOTE]
> Fehlt die Datei `/BepInEx/LogOutput.log` nach einem Neustart, wurde BepInEx nicht geladen. Prüfe in diesem Fall im **Config-Editor**, ob **BepInEx (Mod-Loader)** eingeschaltet ist.

## Server mit dem früheren Produkt Valheim BepInEx

Hast Du noch einen Server mit dem früheren Produkt **Valheim BepInEx**, läuft er wie bisher weiter und startet immer mit BepInEx. Dort musst Du nichts umstellen, Deine Mods lädst Du wie gewohnt in den Ordner `/BepInEx/plugins/` hoch.

## Spieler auf Konsolen

Spieler auf Xbox, PlayStation und über den Game Pass können keine Mods installieren. Setzt ein Mod voraus, dass ihn auch die Spieler installiert haben, können diese Spieler Deinem Server nicht mehr beitreten. Mods, die nur auf dem Server laufen, sind davon nicht betroffen.
