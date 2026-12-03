---
slug: "max-spieler-aendern"
language: "de"
title: "So änderst Du die maximale Spieleranzahl auf Deinem SCP: Secret Laboratory Server"
description: "Maximale Spieleranzahl auf einem SCP: Secret Laboratory Server ändern"
tags: []
date: "2026-10-02"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["scp-secret-laboratory"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Maximale Spieler ändern"
sort: 19
related: ["gameserver/scp-secret-laboratory/set-up-reserved-slots", "gameserver/scp-secret-laboratory/edit-config-files", "gameserver/scp-secret-laboratory/change-server-name", "gameserver/scp-secret-laboratory/adjust-round-flow"]
---

Wie viele Spieler gleichzeitig auf Deinem Server spielen können, legst Du in der Verwaltung im **Config-Editor** im Feld **Maximale Spieler** fest. Das Feld schreibt die Option `max_players` in die Datei `config_gameplay.txt`. Erlaubt sind Werte von `1` bis `100`, der Standardwert ist `20`.

## Grenzen für die Spieleranzahl

Bevor Du den Wert änderst, beachte diese Grenzen:

- **Verifizierte Server höchstens 60**: Verifizierte Server dürfen im Normalfall maximal 60 Slots haben – Server mit mehr als 60 Slots werden von der Serverliste entfernt. Mehr dazu in der Anleitung [Server verifizieren lassen](/tutorials/gameserver/scp-secret-laboratory/get-server-verified).
- **Reservierte Slots**: Spieler mit reserviertem Slot können auch einem vollen Server beitreten – die Spieleranzahl kann dann über `max_players` liegen. Mehr dazu im Abschnitt [Zusammenspiel mit reservierten Slots](#zusammenspiel-mit-reservierten-slots).

## Spieleranzahl ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und navigiere zum **Config-Editor**.

2. **Spieleranzahl anpassen**\
   Trage im Bereich **Allgemein** im Feld **Maximale Spieler** die gewünschte Spieleranzahl ein.

   > [!NOTE]
   > **Beispiel**\
   > Für einen Server mit 32 Slots trägst Du `32` ein.

3. **Speichern und neu starten**\
   Klicke auf **Prüfen und speichern** und wähle **Neu starten**. Die neue Spieleranzahl gilt erst nach dem Start.

## Zusammenspiel mit reservierten Slots

Steht `use_reserved_slots` in der `config_gameplay.txt` auf `true` (Standard), können Spieler aus der Datei `UserIDReservedSlots.txt` auch dann noch beitreten, wenn bereits `max_players` Spieler auf dem Server sind. Die Spieleranzahl kann dadurch über `max_players` liegen.

Steht `use_reserved_slots` auf `false`, gelten keine reservierten Slots – dann ist `max_players` die Obergrenze für alle. `use_reserved_slots` änderst Du per SFTP direkt in der `config_gameplay.txt`. Wie Du die Liste befüllst, erfährst Du in der Anleitung [Reservierte Slots einrichten](/tutorials/gameserver/scp-secret-laboratory/set-up-reserved-slots).

## Mindestanzahl für den Rundenstart

> [!NOTE]
> Eine Runde startet erst, wenn mindestens 2 Spieler auf dem Server sind.
