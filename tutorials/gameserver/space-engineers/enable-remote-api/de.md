---
slug: "remote-api-aktivieren"
language: "de"
title: "So aktivierst Du die Remote API auf Deinem Space Engineers Server"
description: "Remote API auf einem Space Engineers Server aktivieren"
tags: []
date: "2026-07-08"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["space-engineers"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Remote API aktivieren"
sort: 8
related: ["gameserver/space-engineers/enable-experimental-mode", "gameserver/space-engineers/enable-ingame-scripts", "gameserver/space-engineers/join-server", "gameserver/space-engineers/kick-ban-players"]
---

Die Remote API (VRage Remote API) ermöglicht die Fernverwaltung Deines Servers über eine Schnittstelle – zum Beispiel, um den Serverstatus abzufragen oder den Server über externe Tools zu steuern.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Remote API aktivieren**\
   Wechsle im Config-Editor in den **Expertenmodus**. Schalte im Bereich **Server** den Schalter **Remote-API** ein, um sie zu aktivieren, oder aus, um sie zu deaktivieren.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu, damit die Änderung übernommen wird.

> [!NOTE]
> Den Port für die Remote API legt EmeraldHost für Deinen Server fest. Du siehst ihn im Expertenmodus im Feld **Remote-API-Port**, ändern kannst Du ihn nicht.
>
> Den Schlüssel, den externe Tools für den Zugriff brauchen, findest Du in der Datei `/config/SpaceEngineers-Dedicated.cfg` im Eintrag `<RemoteSecurityKey>`. Dein Server erhält bei der Einrichtung einen eigenen, zufälligen Schlüssel.
