---
slug: "slots-erhoehen"
language: "de"
title: "So erhöhst Du die Slots auf einem Minecraft Java Edition Server"
description: "Die maximale Spieleranzahl (max-players) eines Minecraft Java Edition Servers im Config-Editor oder per SFTP ändern"
tags: []
date: "2025-06-19"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Slots erhöhen"
sort: 22
related: ["gameserver/use-config-editor", "gameserver/change-resources", "gameserver/minecraft/improve-performance", "gameserver/establish-sftp-connection"]
---

Die Slots Deines Minecraft Servers legen fest, wie viele Spieler gleichzeitig online sein dürfen. In der Verwaltung Deines Servers heißt die Einstellung **Maximale Spieler** und Du änderst sie im **Config-Editor**, ohne eine Datei von Hand zu bearbeiten.

## Slots im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Maximale Spieler finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Allgemein**. Dort findest Du die Einstellung **Maximale Spieler**. Alternativ suchst Du oben im Suchfeld nach „Spieler“, im **Expertenmodus** auch nach dem Schlüssel `max-players`.

3. **Wert ändern**\
   Trage die gewünschte Anzahl an Spielern ein. Der Standardwert ist `20` („Standard: 20“), angezeigt wird der Bereich 1 bis 500. Du kannst bis zu `1000` eintragen. Ein Wert über 500 ist gültig, der Config-Editor weist Dich dann mit „Liegt außerhalb von 1 bis 500. Der Wert bleibt gültig.“ darauf hin. Unten erscheint die Leiste **Ungespeicherte Änderungen**.

   ![Config-Editor, Suche „Maximale Spieler“, Karte „Allgemein“: das Feld „Maximale Spieler“ mit dem Wert 40 ist markiert](images/01-maximale-spieler.webp)

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**.

5. **Speicherart wählen**\
   Wähle unter **Beim Speichern** entweder **Neu starten** oder **Gestoppt lassen** und bestätige mit **Stoppen, speichern und starten** bzw. **Stoppen und speichern**. Bei beiden Varianten wird Dein Server zuerst gestoppt, alle verbundenen Spieler werden dabei getrennt. **Ohne Neustart** ist hier nicht möglich, weil der Server die `server.properties` beim Stoppen überschreibt.

   ![Dialog „Änderungen speichern“ mit der Änderung an „Maximale Spieler“, „Beim Speichern“ mit der gewählten Option „Neu starten“ (1) und der Button „Stoppen, speichern und starten“ (2)](images/02-aenderungen-speichern.webp)

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderung wird direkt gespeichert und gilt beim nächsten Start. Mehr zu Modi, Suche und Speichern findest Du in [So nutzt Du den Config-Editor](/tutorials/gameserver/use-config-editor).

Bist Du nicht Inhaber des Teams, brauchst Du in Deiner Rolle das Recht **Config-Editor**, sonst siehst Du den Eintrag in der Seitenleiste nicht.

## Slots per SFTP ändern

Möchtest Du die Datei lieber selbst bearbeiten, geht das auch per SFTP.

> [!WARNING]
> Stoppe Deinen Server, bevor Du die `server.properties` bearbeitest. Der Server überschreibt die Datei beim Stoppen, eine Änderung am laufenden Server geht dabei verloren.

1. **Server stoppen**\
   Klicke in der Verwaltung Deines Servers rechts in der Kopfzeile auf **Stoppen** und bestätige im Dialog **Stoppen bestätigen** mit **Stoppen**. Warte, bis der Server **Offline** ist. Mehr dazu in [Übersicht und Start/Stopp](/tutorials/gameserver/server-overview-and-power).

2. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server und öffne die Datei `server.properties`.

3. **Eintrag ändern**\
   Suche den Eintrag `max-players` und ändere den Wert auf die gewünschte Anzahl an Spielern, z.B.:

   ```properties
   max-players=20
   ```

4. **Server starten**\
   Speichere die Datei und klicke in der Kopfzeile auf **Starten**.

## Genug Arbeitsspeicher einplanen

Mehr Spieler brauchen mehr Arbeitsspeicher. Erhöhst Du die Slots deutlich, prüfe, ob die Ressourcen Deines Servers noch ausreichen. Mehr Arbeitsspeicher buchst Du über [Ressourcen ändern](/tutorials/gameserver/change-resources).

> [!TIP]
> Wenn etwas nicht klappt, öffne im Dashboard ein Support-Ticket. Weitere Tipps für einen flüssigen Server findest Du in [Performance verbessern](/tutorials/gameserver/minecraft/improve-performance).
