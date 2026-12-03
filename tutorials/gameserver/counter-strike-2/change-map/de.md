---
slug: "map-aendern"
language: "de"
title: "So änderst Du die Map auf Deinem Counter-Strike 2 Server"
description: "Map auf einem Counter-Strike 2 Server ändern"
tags: []
date: "2026-04-03"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["counter-strike-2"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Map ändern"
sort: 2
related: ["gameserver/counter-strike-2/add-workshop-maps", "gameserver/counter-strike-2/change-game-mode", "gameserver/counter-strike-2/configure-server", "gameserver/counter-strike-2/create-backup"]
---

## Map über die Verwaltung ändern

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Map auswählen**\
   Wähle im Bereich **Allgemein** im Feld **Startkarte** die gewünschte Karte aus. Standard ist **Dust II**.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

> [!TIP]
> Alternativ wählst Du die Startkarte in der Verwaltung auf der Seite **Welten**: Klicke in der Zeile der gewünschten Karte auf das Menü (**…**) und wähle **Als Standard festlegen** oder **Jetzt wechseln**. Mehr dazu unter [Welten und Spielstände verwalten](/tutorials/gameserver/manage-worlds).

## Verfügbare Maps

| Map | Typ |
|-----|-----|
| `de_dust2` | Defusal |
| `de_mirage` | Defusal |
| `de_inferno` | Defusal |
| `de_nuke` | Defusal |
| `de_overpass` | Defusal |
| `de_ancient` | Defusal |
| `de_ancient_night` | Defusal |
| `de_anubis` | Defusal |
| `de_vertigo` | Defusal |
| `de_train` | Defusal |
| `de_cache` | Defusal |
| `de_boulder` | Defusal |
| `de_debris` | Defusal |
| `de_eldorado` | Defusal |
| `de_fachwerk` | Defusal |
| `de_poseidon` | Defusal |
| `cs_italy` | Hostage |
| `cs_office` | Hostage |
| `cs_shelter` | Hostage |
| `ar_baggage` | Arms Race |
| `ar_pool_day` | Arms Race |
| `ar_shoots` | Arms Race |
| `ar_shoots_night` | Arms Race |

Workshop-Maps kannst Du nicht als Startkarte auswählen. Wie Du sie lädst, erfährst Du unter [Workshop Maps hinzufügen](/tutorials/gameserver/counter-strike-2/add-workshop-maps).

## Map über die Konsole wechseln

Du kannst die Map auch live über die **Server-Konsole** in der Verwaltung wechseln:

```text
changelevel de_dust2
```
