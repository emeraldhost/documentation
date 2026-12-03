---
slug: "server-beitreten"
language: "de"
title: "So trittst Du Deinem Citadel Forged with Fire Server bei"
description: "Einem Citadel Forged with Fire Server beitreten"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["citadel-forged-with-fire"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server beitreten"
sort: 5
related: ["gameserver/citadel-forged-with-fire/add-savegame", "gameserver/citadel-forged-with-fire/create-backup", "gameserver/citadel-forged-with-fire/download-savegame", "gameserver/citadel-forged-with-fire/kick-ban-players"]
---

Deinen Citadel Forged with Fire Server erreichst Du über den Serverbrowser im Spiel, indem Du dort nach dem **Namen Deines Servers** suchst.

> [!IMPORTANT]
> In der öffentlichen Serverliste erscheint Dein Server nur, wenn in der Verwaltung im **Config-Editor** der Schalter **Privater Server** im Bereich **Allgemein** ausgeschaltet ist. Nach der Installation ist er eingeschaltet. Schalte ihn aus, klicke auf **Prüfen und speichern** und wähle **Neu starten**.

## Verbindungsdaten finden

> [!IMPORTANT]
> Für den Beitritt brauchst Du den **Namen Deines Servers**. Du legst ihn im **Config-Editor** im Feld **Servername** fest. Die IP-Adresse sowie den Game Port und den Query Port findest Du in der **Verwaltung** – sie sind für die Suche im Spiel selbst nicht nötig, aber wichtig, falls Dein Server nicht in der Liste auftaucht.

## Über den Serverbrowser beitreten

1. **Citadel Forged with Fire starten**\
   Starte das Spiel und warte, bis das Hauptmenü geladen ist.

2. **Join Game öffnen**\
   Wähle im Hauptmenü **Join Game**. Es öffnet sich die Serverliste.

3. **Server suchen**\
   Gib im Suchfeld der Serverliste den Namen Deines Servers ein.

4. **Beitreten**\
   Wähle Deinen Server aus der Liste aus und klicke auf **Join**.

5. **Charakter erstellen**\
   Beim ersten Beitritt legst Du Deinen Charakter an. Dein Fortschritt wird anschließend auf dem Server gespeichert und beim nächsten Beitritt wieder geladen.

> [!NOTE]
> Ein Menüpunkt für eine Direktverbindung per `IP:Port` ist in Citadel Forged with Fire nicht vorhanden. Der Serverbrowser ist der vorgesehene Weg auf Deinen Server – such dort einfach nach dem Servernamen.

> [!NOTE]
> **Passwortgeschützter Server**\
> Ist im **Config-Editor** im Feld **Server-Passwort** ein Beitrittspasswort gesetzt, benötigst Du es beim Verbinden. Leer gelassen ist Dein Server offen. Gib das Passwort nur an die Spieler weiter, die auf Deinen Server sollen.

## Welche Ports nutzt Citadel Forged with Fire?

> [!NOTE]
> Ein Server belegt mehrere Ports. Game Port und Query Port laufen dabei über **UDP**:
>
> | Konfigurationswert | Verwendung |
> |--------------------|------------|
> | `ConnectionPort` | Game Port – über ihn läuft die eigentliche Verbindung der Spieler zum Server |
> | `QueryPort` | Query Port – über ihn meldet sich Dein Server an der Serverliste an und wird dort gefunden |
> | `SteamPort` | Kommunikation mit Steam |
>
> Welche Ports für Deinen Server gelten, siehst Du in der **Verwaltung**. Game Port und Query Port legt EmeraldHost für Deinen Server fest und schreibt sie bei jedem Start in die `Game.ini`. Diese Werte kannst Du nicht ändern.

## Server wird nicht gefunden

> [!WARNING]
> **Server erscheint nicht in der Liste**\
> Taucht Dein Server im Serverbrowser nicht auf, prüfe zuerst, ob im **Config-Editor** der Schalter **Privater Server** ausgeschaltet ist. Starte Deinen Server danach neu. Direkt nach dem ersten Start kann es außerdem einige Minuten dauern, bis der Server in der Liste erscheint.

> [!CAUTION]
> **Join-Schaltfläche lässt sich nicht anklicken**\
> Der Port in der `Engine.ini` muss dem Game Port entsprechen. Die Verwaltung schreibt ihn bei jedem Start als `Port=` in den Abschnitt `[URL]` der Datei `/Citadel/Saved/Config/WindowsServer/Engine.ini`, Du musst dort nichts eintragen. Starte Deinen Server neu. Lässt sich der Beitritt danach immer noch nicht auslösen, wende Dich an den Support.

> [!NOTE]
> **Wo liegt die Konfiguration?**\
> Die Konfigurationsdateien Deines Servers liegen im Ordner `/Citadel/Saved/Config/WindowsServer/`.
