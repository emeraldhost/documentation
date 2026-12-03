---
slug: "server-beitreten"
language: "de"
title: "So trittst Du Deinem Midnight Ghost Hunt Server bei"
description: "Einem Midnight Ghost Hunt Server beitreten"
tags: []
date: "2026-07-31"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["midnight-ghost-hunt"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server beitreten"
sort: 2
related: ["gameserver/midnight-ghost-hunt/create-backup"]
---

Deinen Midnight Ghost Hunt Server findest Du im Spiel über die **Serverliste**. Dort erscheint er unter seinem **Servernamen** in der **Region**, die für Deinen Server eingestellt ist. Region und Passwort werden beim Start des Servers übergeben.

## Verbindungsdaten finden

> [!IMPORTANT]
> Die Region und ein eventuell gesetztes Passwort findest Du in der Verwaltung Deines Servers im **Config-Editor** im Bereich **Allgemein**, in den Feldern **Region** und **Server-Passwort**. Den Servernamen legt EmeraldHost für Deinen Server fest. Du kannst ihn in der Verwaltung nicht ändern.

Ein Midnight Ghost Hunt Server belegt mehrere Ports, die Dir beim Anlegen des Servers automatisch zugewiesen werden:

| Port | Aufgabe |
|------|---------|
| **Game Port** | Über diesen Port läuft die eigentliche Verbindung zum Server. |
| **Query Port** | Über diesen Port beantwortet Dein Server Serverabfragen, damit er in der Liste im Spiel auftaucht. |
| **Beacon Port** | Zusätzlicher Port, den das Spiel für die Verbindung braucht. |

> [!NOTE]
> Du musst keine Ports von Hand freigeben. Alle Ports sind auf Deinem Server bereits eingerichtet und offen. Den Query Port und den Beacon Port siehst Du im **Config-Editor** in den Feldern **Query-Port** und **Beacon-Port**, sobald Du in den **Expertenmodus** wechselst. Ändern kannst Du sie nicht.

## Server beitreten

1. **Server starten**\
   Starte Deinen Server in der Verwaltung und warte, bis er vollständig hochgefahren ist. Erst danach ist er erreichbar und taucht in der Serverliste auf.

2. **Region prüfen**\
   Sieh im **Config-Editor** nach, welche **Region** für Deinen Server eingestellt ist. Nur in dieser Region erscheint er im Spiel.

3. **Midnight Ghost Hunt starten**\
   Starte Midnight Ghost Hunt über Steam auf Deinem PC.

4. **Serverliste öffnen**\
   Öffne im Spiel die Liste der verfügbaren Server.

5. **Nach Deinem Server suchen**\
   Suche in der Liste nach dem Namen Deines Servers. Achte darauf, dass Du in der Region suchst, die für Deinen Server eingestellt ist.

6. **Passwort eingeben**\
   Ist für Deinen Server ein Passwort gesetzt, wirst Du beim Beitreten danach gefragt. Gib das Passwort aus dem Feld **Server-Passwort** ein.

7. **Server beitreten**\
   Wähle Deinen Server aus der Liste aus und tritt ihm bei. Du landest anschließend in der laufenden beziehungsweise nächsten Runde.

## Region Deines Servers

Die Region entscheidet, unter welchem Gebiet Dein Server in der Serverliste einsortiert wird. Wähle sie im **Config-Editor** im Feld **Region** passend zu dem Ort, an dem die meisten Deiner Mitspieler sitzen. Nach der Installation ist **Osteuropa** eingestellt. Folgende Regionen stehen zur Auswahl:

- Nordamerika
- Südamerika
- Westeuropa
- Nordeuropa
- Osteuropa
- Naher Osten
- Asien
- Afrika
- Ozeanien

> [!NOTE]
> Suchst Du in einer anderen Region, als für Deinen Server eingestellt ist, findest Du ihn nicht. Sag Deinen Mitspielern also am besten direkt, in welcher Region sie suchen müssen.

## Passwortgeschützter Server

Ist für Deinen Server ein Passwort hinterlegt, benötigen alle Mitspieler dieses Passwort, um beitreten zu können. Gib es deshalb nur an die Personen weiter, die auf Deinem Server spielen sollen. Das Passwort legst Du im **Config-Editor** im Feld **Server-Passwort** fest. Leerzeichen sowie die Zeichen `"`, `\`, `,` und `)` sind nicht erlaubt. Lässt Du das Feld leer, ist Dein Server offen.

> [!WARNING]
> Änderungen am Passwort werden erst beim nächsten Start des Servers übernommen. Starte Deinen Server nach einer Änderung über die Verwaltung neu.

## Dein Server erscheint nicht in der Liste

> [!WARNING]
> Taucht Dein Server nicht in der Serverliste auf, arbeite diese Punkte der Reihe nach ab:
>
> - **Server wirklich online?** Prüfe in der Verwaltung, ob der Server läuft und nicht gerade neu startet oder ein Update installiert.
> - **Nach dem Start etwas Zeit geben.** Direkt nach dem Start dauert es einen Moment, bis der Server in der Liste auftaucht.
> - **Richtige Region gewählt?** Dein Server erscheint ausschließlich in der Region, die für ihn eingestellt ist.
> - **Liste aktualisieren.** Verlasse die Serverliste im Spiel und öffne sie erneut, damit die Liste neu abgefragt wird.
> - **Etwas geändert?** Region und Passwort werden beim Start des Servers übergeben. Nach einer Änderung musst Du den Server neu starten, damit die neuen Werte übernommen werden.
