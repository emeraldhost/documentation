---
slug: "gamemode-veraendern"
language: "de"
title: "So änderst Du den Spielmodus auf Deinem Minecraft Java Edition Server"
description: "Den Spielmodus eines Spielers ändern und den Standard-Spielmodus für neue Spieler im Dashboard oder per Befehl festlegen"
tags: []
date: "2025-08-09"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spielmodus ändern"
sort: 21
related: ["gameserver/minecraft/manage-players", "gameserver/minecraft/grant-op-rights", "gameserver/use-config-editor", "gameserver/use-console"]
---

Den **Spielmodus** eines einzelnen Spielers änderst Du direkt auf seiner Detailseite unter **Spieler**. Mit welchem Spielmodus neue Spieler starten, legst Du im **Config-Editor** fest. Den Spielmodus eines Spielers kannst Du alternativ auch per Befehl in der Konsole oder im Ingame-Chat ändern.

## Spielmodus eines Spielers ändern

Über das Dashboard geht das nur, wenn Dein Server läuft und der Spieler gerade auf dem Server spielt.

1. **Spieler öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Spieler**.

2. **Detailseite öffnen**\
   Klicke in der Liste auf den Namen des Spielers oder im Menü der Zeile auf **Details**.

3. **Spielmodus wählen**\
   Wähle unter **Spielmodus** einen der Modi **Überleben**, **Kreativ**, **Abenteuer** oder **Zuschauer**. Wir schicken den Befehl sofort an die Konsole, danach erscheint „Spielmodus … gesendet“.

   ![Detailseite des Spielers Luca, Karte mit dem Profil: die Auswahl „Spielmodus“ mit Überleben, Kreativ, Abenteuer und Zuschauer ist markiert, Überleben ist gewählt](images/01-spielmodus-spieler.webp)

> [!NOTE]
> Der markierte Modus ist der Stand vom letzten Speichern der Spielerdatei. Hat der Spieler seinen Modus seitdem im Spiel gewechselt, siehst Du das erst nach dem nächsten Speichern.

Ist der Spielmodus ausgegraut, nennt Dir der Hinweis darunter den Grund:

| Hinweis | Was Du tun kannst |
| --- | --- |
| „Geht nur, wenn Dein Server läuft.“ | Starte Deinen Server. |
| „Geht nur, wenn … gerade auf dem Server spielt.“ | Warte, bis der Spieler online ist. |
| „Dafür fehlt Dir das Recht, Spieler zu verwalten.“ | Frag in Deinem Team nach dem Recht **Spieler verwalten**. |

**Zuschauer** bietet Dir die Detailseite erst ab Minecraft 1.8 an.

## Standard-Spielmodus für neue Spieler festlegen

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Spielmodus wählen**\
   Wähle im Bereich **Gameplay** unter **Spielmodus** den gewünschten Modus. Mit diesem Modus starten neue Spieler. Standard ist **Überleben**.

3. **Spielmodus erzwingen (optional)**\
   Schalte **Spielmodus erzwingen** ein, wenn jeder Spieler beim Beitreten auf diesen Spielmodus gesetzt werden soll, auch Spieler, die schon einmal auf Deinem Server waren.

   ![Config-Editor, Suche „Spielmodus“, Karte „Gameplay“: die Felder „Spielmodus“ mit Überleben (1) und „Spielmodus erzwingen“ (2) sind markiert](images/02-standard-spielmodus.webp)

4. **Speichern**\
   Klicke auf **Prüfen und speichern**. Ist Dein Server gestoppt, speichern wir sofort. Läuft er, wählst Du im Dialog **Änderungen speichern**, ob wir ihn danach **Neu starten** oder **Gestoppt lassen**.

> [!IMPORTANT]
> Beide Einstellungen stehen in der Datei `server.properties`, die Dein Server nur beim Start liest. Läuft Dein Server, stoppen wir ihn zum Speichern. Wer gerade spielt, verliert dabei die Verbindung.

## Spielmodus per Befehl ändern

Den Befehl `gamemode` kannst Du in der Konsole Deines Servers oder im Ingame-Chat nutzen. Dafür nutzt Du diese Werte:

| Spielmodus im Dashboard | Wert im Befehl |
| --- | --- |
| **Überleben** | `survival` |
| **Kreativ** | `creative` |
| **Abenteuer** | `adventure` |
| **Zuschauer** | `spectator` |

### In der Konsole

1. **Konsole öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Konsole**. Alternativ nutzt Du die Karte **Live Konsole** auf der **Übersicht**.

2. **Befehl senden**\
   Gib den Befehl ohne Slash (/) in das Feld **Befehl eingeben...** ein und ersetze `<Spielername>` durch den Namen des Spielers:

   ```text
   gamemode creative <Spielername>
   ```

   ![Karte „Live Konsole“ mit den Startzeilen des Servers, das Eingabefeld mit dem Befehl gamemode creative Luca ist markiert](images/03-konsole-gamemode.webp)

### Im Ingame-Chat

Im Spiel brauchst Du dafür Operator-Rechte ab Level 2. Wie Du sie vergibst, steht unter [OP-Rechte vergeben](/tutorials/gameserver/minecraft/grant-op-rights).

1. **Chat öffnen**\
   Öffne in Minecraft den Chat, standardmäßig mit der Taste `T`.

2. **Befehl eingeben**\
   Gib den Befehl mit Slash ein und drücke Enter:

   ```text
   /gamemode creative <Spielername>
   ```

> [!TIP]
> Auf der Seite **Spieler** verwaltest Du auch Allowlist, Operatoren und Banns. Mehr dazu findest Du unter [Spieler verwalten](/tutorials/gameserver/minecraft/manage-players).

Wenn etwas nicht klappt, öffne im Dashboard ein Support-Ticket.
