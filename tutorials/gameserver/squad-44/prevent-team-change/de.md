---
slug: "teamwechsel-verhindern"
language: "de"
title: "So verhinderst Du den Teamwechsel auf Deinem Squad 44 Server"
description: "Teamwechsel auf einem Squad 44 Server verhindern"
tags: []
date: "2026-04-28"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["squad-44"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Teamwechsel verhindern"
sort: 11
related: ["gameserver/squad-44/force-team-balance", "gameserver/squad-44/join-server", "gameserver/squad-44/record-demos", "gameserver/squad-44/set-server-password"]
---

Du kannst verhindern, dass Spieler in das Team wechseln, das schon mehr Spieler hat. Möchtest Du Teamwechsel ganz verbieten, nutze stattdessen [Teamwechsel erlauben](/tutorials/gameserver/squad-44/allow-team-change).

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Kein Wechsel ins größere Team anpassen**\
   Stelle im Bereich **Teams** den Schalter **Kein Wechsel ins größere Team** ein:
   - Eingeschaltet (Standard): Spieler dürfen nicht in das Team wechseln, das schon mehr Spieler hat
   - Ausgeschaltet: Spieler dürfen auch in das größere Team wechseln

   Im Feld **Erlaubter Teamunterschied** legst Du fest, um wie viele Spieler sich die Teams unterscheiden dürfen (`1` bis `20`, Standard `3`). Das Feld gilt nur, wenn der Schalter eingeschaltet ist.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.
