---
slug: "mods-hinzufuegen"
language: "de"
title: "So fügst Du Mods zu Deinem Terraria tModLoader Server hinzu"
description: "Installation von Mods auf einem Terraria: tModloader Server"
tags: []
date: "2023-10-15"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["terraria-tmodloader"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Mods hinzufügen"
sort: 3
related: ["gameserver/terraria-tmodloader/add-admin", "gameserver/terraria-tmodloader/add-savegame", "gameserver/terraria-tmodloader/add-world", "gameserver/terraria-tmodloader/create-backup"]
---

## Voraussetzungen

- Eine [SFTP-Verbindung](/tutorials/gameserver/establish-sftp-connection) zu Deinem Server, z.B. mit FileZilla oder WinSCP

## Schritte

1. **Mods herunterladen**\
   Suche und lade die gewünschten Mods (`.tmod`-Dateien) von der offiziellen tModLoader-Webseite oder einer anderen vertrauenswürdigen Quelle herunter.

    > [!WARNING]
    > Bitte achte darauf, dass die Mods mit der tModLoader-Version Deines Servers kompatibel sind. Sonst kann es passieren, dass Dein Gameserver nicht mehr startet. Die Version legst Du in der Verwaltung im **Config-Editor** im **Expertenmodus** im Feld **tModLoader-Version** fest (`latest` für die neueste oder eine feste Version wie `v2023.06.25.36`).

2. **Mods hochladen**\
   Verbinde Dich per SFTP mit Deinem Server und lade die `.tmod`-Dateien in den Ordner `/mods` hoch. Fehlt der Ordner, lege ihn an.

3. **Mods aktivieren**\
   Öffne in der Verwaltung den **Config-Editor** und trage im Bereich **Mods** im Feld **Aktive Mods** jede Mod als eigenen Eintrag ein. Einzutragen ist der interne Name der Mod, also der Dateiname der `.tmod`-Datei ohne Endung (z.B. `CalamityMod` für `CalamityMod.tmod`). Speichere die Einstellung.

    > [!NOTE]
    > Das Feld schreibt die Liste in die Datei `/mods/enabled.json`. Fehlt die Datei, legt der **Config-Editor** sie beim Speichern an. Du musst sie nicht selbst erstellen.

4. **Server starten**\
   Starte Deinen Terraria-Server über die Verwaltung.
   - Verbinde Dich über das Terraria-Spiel mit Deinem Server und überprüfe, ob die Mods korrekt geladen wurden.

5. **Mods bei den Spielern**\
   Stelle sicher, dass alle Spieler, die Deinem Server beitreten möchten, dieselben Mods installiert und aktiviert haben, damit sie problemlos auf dem Server spielen können.

Das war's! Mit diesen Schritten solltest Du in der Lage sein, Mods auf Deinem Terraria: tModLoader Server zu installieren und zu verwenden.
