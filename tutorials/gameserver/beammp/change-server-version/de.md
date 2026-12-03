---
slug: "server-version-aendern"
language: "de"
title: "So änderst Du die Server Version auf Deinem BeamMP Server"
description: "BeamMP Server Version auf einem BeamMP Server ändern"
tags: []
date: "2026-04-10"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["beammp"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server Version ändern"
sort: 15
related: ["gameserver/beammp/change-server-description", "gameserver/beammp/change-server-name", "gameserver/beammp/create-backup", "gameserver/beammp/download-savegame"]
---

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Expertenmodus aktivieren**\
   Wechsle im **Config-Editor** in den **Expertenmodus**. Erst dort siehst Du das Feld für die Version.

4. **Version eintragen**\
   Trage im Bereich **Server** die gewünschte Version im Feld **Serverversion** ein.

   > [!TIP]
   > **Beispiel**
   >
   > ```text
   > v3.9.3
   > ```

   Alle verfügbaren Versionen findest Du auf [GitHub](https://github.com/BeamMP/BeamMP-Server/releases). Unterstützt werden Versionen ab `v3.1.2`. Trage `latest` ein (Standard), um immer die neueste Version zu verwenden.

5. **Automatische Updates prüfen**\
   Der Schalter **Automatische Updates** im Bereich **Server** muss eingeschaltet sein (Standard). Nur dann wird beim Start auf die eingetragene Version gewechselt. Mit `latest` holt der Server beim Start dann die neueste Version, eine feste Nummer bleibt bei genau dieser Version.

6. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!NOTE]
> Findet der Server die eingetragene Version beim Start nicht, startet er weiter mit der installierten Version. Prüfe in diesem Fall die Schreibweise der Version.
