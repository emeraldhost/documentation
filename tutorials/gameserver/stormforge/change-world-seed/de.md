---
slug: "welt-seed-aendern"
language: "de"
title: "So änderst Du den Welt Seed Deines Stormforge Servers"
description: "Welt Seed Deines Stormforge Servers im Config-Editor eintragen und mit einer neuen Welt wirksam machen."
tags: []
date: "2026-11-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["stormforge"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Welt Seed ändern"
sort: 10
related: ["gameserver/stormforge/reset-world", "gameserver/stormforge/change-world-settings", "gameserver/stormforge/create-backup", "gameserver/stormforge/download-savegame"]
---

Der Welt Seed ist die Grundlage der Welt-Generierung. Du legst ihn in der Verwaltung im **Config-Editor** im Feld **Seed** fest. Im Spiel wird bei Seeds zwischen Groß- und Kleinschreibung unterschieden, übernimm einen Seed deshalb genau so, wie Du ihn bekommen hast.

> [!WARNING]
> Der Seed wird nur verwendet, wenn eine neue Welt generiert wird. Ein neuer Seed baut eine bestehende Welt nicht um. Damit er wirkt, brauchst Du eine neue Welt, siehe [Welt zurücksetzen](/tutorials/gameserver/stormforge/reset-world).

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Seed eintragen**\
   Trage im Bereich **Welt** im Feld **Seed** Deinen Seed ein (höchstens 64 Zeichen), zum Beispiel `Smaragdkueste`.

4. **Speichern**\
   Klicke auf **Prüfen und speichern** und wähle **Gestoppt lassen**. Der Server wird gestoppt, und der Seed wird in die Datei `settings.json` geschrieben.

5. **Neue Welt generieren lassen**\
   Folge jetzt der Anleitung [Welt zurücksetzen](/tutorials/gameserver/stormforge/reset-world), Dein Server ist dafür bereits gestoppt. Beim Start am Ende dieser Anleitung generiert der Server eine neue Welt mit Deinem Seed.

> [!NOTE]
> Im Auslieferungszustand ist der Seed leer. Du kannst das Feld auch leer lassen.

> [!TIP]
> Das Feld **Seed** schreibt den Schlüssel `seed` im Block `worldSettings` der Datei `settings.json`. Bearbeitest Du die Datei stattdessen von Hand, achte darauf, dass sie gültiges JSON bleibt. Was bei einer fehlerhaften `settings.json` passiert, liest Du unter [Welt-Einstellungen ändern](/tutorials/gameserver/stormforge/change-world-settings).
