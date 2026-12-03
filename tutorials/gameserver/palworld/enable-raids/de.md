---
slug: "raids-aktivieren"
language: "de"
title: "So aktivierst oder deaktivierst Du Raids auf Deinem Palworld Server"
description: "Raids auf einem Palworld Server aktivieren oder deaktivieren"
tags: []
date: "2026-02-28"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["palworld"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Raids aktivieren"
sort: 21
related: ["gameserver/palworld/enable-hardcore-mode", "gameserver/palworld/enable-pvp", "gameserver/palworld/add-mods", "gameserver/palworld/join-server"]
---

Du kannst einstellen, ob feindliche Überfälle auf Spielerbasen stattfinden. Im Dashboard heißt die Einstellung **Überfälle auf Basen**. Auf Deinem Server ist sie standardmäßig **aus**, Basen bleiben also in Ruhe, bis Du sie einschaltest.

## Raids im Config-Editor einstellen

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellung finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Gameplay**. Dort findest Du die Einstellung **Überfälle auf Basen**. Alternativ suchst Du oben im Suchfeld nach „Überfälle“.

3. **Raids ein- oder ausschalten**\
   Schalte **Überfälle auf Basen** ein, damit Gegnergruppen von Zeit zu Zeit die Basen der Spieler angreifen. Ausgeschaltet bleiben die Basen in Ruhe. Unten erscheint die Leiste **Ungespeicherte Änderungen**.

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**.

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr dazu findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

| Einstellung | Beschreibung |
|-------------|-------------|
| An | Raids aktiviert |
| Aus | Raids deaktiviert (Standard) |

> [!WARNING]
> Ändere den Eintrag `bEnableInvaderEnemy` nicht direkt in der `PalWorldSettings.ini`. Die Verwaltung schreibt ihn bei jedem Serverstart mit dem Wert aus dem **Config-Editor** neu, eine Änderung in der Datei hat deshalb keine Wirkung.
