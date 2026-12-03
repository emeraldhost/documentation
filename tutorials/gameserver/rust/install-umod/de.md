---
slug: "umod-installieren"
language: "de"
title: "So installierst Du uMod auf Deinem Rust Server"
description: "uMod (ehemals Oxide) auf einem Rust Server installieren"
tags: []
date: "2026-04-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["rust"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "uMod installieren"
sort: 13
related: ["gameserver/rust/change-world-size", "gameserver/rust/create-backup", "gameserver/rust/join-server", "gameserver/rust/set-custom-map-url"]
---

uMod (ehemals Oxide) ist das meistverwendete Mod-Framework für Rust und bietet Zugriff auf tausende Plugins. Auf EmeraldHost kannst Du uMod direkt über die Verwaltung aktivieren. Dein Server lädt uMod dann bei jedem Start herunter und hält es aktuell.

> [!WARNING]
> uMod läuft nur auf der normalen Version von Rust, nicht auf einer Steam-Beta-Branch wie `staging`. Ist eine Beta-Branch eingetragen, startet Dein Server ohne uMod und weist in der Konsole darauf hin. Brauchst Du Plugins auf einer Beta-Branch, wähle als **Mod-Framework** stattdessen **Carbon**.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **uMod aktivieren**\
   Wähle im Bereich **Allgemein** im Feld **Mod-Framework** den Eintrag **uMod (Oxide)** aus.

   > [!NOTE]
   > Steht das **Mod-Framework** auf **Nach uMod-Schalter**, entscheidet der Schalter **uMod (Oxide)** darüber, ob uMod geladen wird. Du kannst dann auch einfach diesen Schalter einschalten.

4. **Branch prüfen**\
   Wechsle in den **Expertenmodus** und prüfe im Bereich **Server und Leistung**, dass das Feld **Steam-Beta-Branch** leer ist. Speichere anschließend die Einstellungen.

5. **Server neu starten**\
   Starte Deinen Server neu. uMod wird beim Start automatisch installiert und geladen.

## Plugins hinzufügen

Nach der Installation von uMod kannst Du Plugins im Ordner `/oxide/plugins/` ablegen. uMod erkennt neue `.cs`-Dateien automatisch und lädt sie bei laufendem Server nach.

Plugins findest Du unter anderem hier:

- [uMod Plugin-Liste](https://umod.org/plugins)

> [!TIP]
> Prüfe nach jedem Rust-Update, ob Deine Plugins noch kompatibel sind. Viele Plugins müssen nach größeren Spielupdates aktualisiert werden. Erstelle vor größeren Änderungen ein [Backup](/tutorials/gameserver/rust/create-backup).
