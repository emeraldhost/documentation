---
slug: "welt-hinzufuegen"
language: "de"
title: "So fügst Du eine Welt zu Deinem Terraria tModLoader Server hinzu"
description: "Übertragen Deiner Terraria-Welt auf einem Terraria: tModloader Server"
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
short_title: "Welt hinzufügen"
sort: 8
related: ["gameserver/terraria-tmodloader/add-mods", "gameserver/terraria-tmodloader/add-savegame", "gameserver/terraria-tmodloader/create-backup", "gameserver/terraria-tmodloader/download-savegame"]
---

## Voraussetzungen

- Eine [SFTP-Verbindung](/tutorials/gameserver/establish-sftp-connection) zu Deinem Server

## Schritte

1. **Dateien erkennen**\
   Links siehst Du Deine lokalen Dateien, rechts die Dateien Deines Servers.

2. **Weltdaten finden**\
   Suche die entsprechende Terraria-Weltdatei auf Deinem Computer (linke Seite).

3. **Weltdaten übertragen**\
   Wähle auf der Serverseite (rechte Seite) den Ordner `/saves/Worlds`. Lade die `.wld` Datei und, falls vorhanden, die gleichnamige `.twld` Datei hoch.
   - Ziehe Deine lokale Weltdatei einfach in den rechten Bereich (Serverseite) oder klicke sie mit der rechten Maustaste an und wähle „Hochladen”.
   - Warte, bis die Welt auf den Server übertragen wurde.

4. **Welt auswählen**\
   Wechsle in der Verwaltung Deines Servers zum **Config-Editor** und trage im Bereich **Welt** im Feld **Weltname** den Dateinamen Deiner Welt ohne `.wld` ein. Erlaubt sind bis zu 20 Zeichen aus Buchstaben, Ziffern, `_` und `-`. Speichere die Einstellung.

5. **Server neu starten**\
   Starte den Server neu und überprüfe, ob Deine Welt korrekt geladen wird.

Jetzt kannst Du Deine Terraria-Welt genießen! Mit diesen Schritten solltest Du Deine Terraria-Welt erfolgreich auf den Terraria: tModloader übertragen können.
