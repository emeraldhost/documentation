---
slug: "lizenz-key-hinterlegen"
language: "de"
title: "So hinterlegst Du den Lizenz Key auf Deinem FiveM Server"
description: "FiveM Lizenz Key auf einem FiveM Server hinterlegen"
tags: []
date: "2026-04-09"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["fivem"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Lizenz Key hinterlegen"
sort: 1
related: ["gameserver/fivem/join-server", "gameserver/fivem/kick-ban-players", "gameserver/fivem/set-port", "gameserver/fivem/set-steam-web-api-key"]
---

Um Deinen FiveM Server korrekt starten zu können, musst Du einen Lizenz Key von Cfx.re im **Config-Editor** im Feld **Lizenzschlüssel** hinterlegen. Ohne gültigen Key wird Dein Server nicht starten.

## Lizenz Key erstellen

1. **Cfx.re Portal öffnen**\
   Öffne das offizielle [Cfx.re Portal](https://portal.cfx.re/).

2. **Anmelden**\
   Logge Dich mit Deinem Cfx.re Account ein oder erstelle einen neuen.

3. **Key generieren**\
   Erstelle einen neuen Lizenz Key für Deinen Server und kopiere ihn.

   > [!NOTE]
   > Beim Erstellen des Keys wirst Du nach der **IP-Adresse** Deines Servers gefragt. Diese findest Du in der Verwaltung Deines Servers.

## Lizenz Key hinterlegen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Lizenzschlüssel eintragen**\
   Trage den generierten Key im Feld **Lizenzschlüssel** ein.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!NOTE]
> Ist **txAdmin** eingeschaltet, schreibt das Feld **Lizenzschlüssel** den Key als `sv_licenseKey` in die `server.cfg` Deines txAdmin-Profils. Das Feld erscheint dann erst, wenn Du die Einrichtung in txAdmin abgeschlossen hast, siehe [txAdmin aktivieren](/tutorials/gameserver/fivem/enable-txadmin).

> [!WARNING]
> Teile Deinen Lizenz Key niemals mit anderen Personen. Jeder Server benötigt einen eigenen, einzigartigen Key.
