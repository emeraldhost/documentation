---
slug: "server-beitreten"
language: "de"
title: "So trittst Du Deinem Solace Crafting Server bei"
description: "Einem Solace Crafting Server beitreten"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["solace-crafting"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server beitreten"
sort: 4
related: ["gameserver/solace-crafting/add-savegame", "gameserver/solace-crafting/create-backup", "gameserver/solace-crafting/download-savegame"]
---

Solace Crafting bietet im Hauptmenü zwei Wege auf einen Dedicated Server: die **Serverliste** und die **Direktverbindung**. Für die Direktverbindung verwendest Du den **Game Port** Deines Servers, nicht den Query Port.

## Verbindungsdaten finden

> [!IMPORTANT]
> Die IP-Adresse sowie den **Game Port** und den **Query Port** Deines Servers findest Du in der **Verwaltung**. Verwende zum Beitreten immer die dort angezeigten Werte – feste Standardwerte gibt es nicht.

## Ports in der Serverkonfiguration eintragen

Solace Crafting liest den Game Port und den Query Port aus seiner Konfigurationsdatei `servercfg.dat`. Diese Werte schreibt die Verwaltung bei jedem Start selbst in die Datei (`port` und `steamQueryPort`), passend zu den Ports, die Deinem Server zugewiesen sind. Du musst hier nichts eintragen.

> [!WARNING]
> Ändere `port` und `steamQueryPort` nicht von Hand in der `servercfg.dat`. Beim nächsten Start überschreibt die Verwaltung Deine Änderung ohnehin wieder.

## Über die Serverliste beitreten

1. **Solace Crafting starten**\
   Starte das Spiel und warte, bis das Hauptmenü geladen ist.

2. **Serverliste öffnen**\
   Wähle im Hauptmenü **Multiplayer: Server List**.

3. **Server auswählen**\
   Suche Deinen Server in der Liste und wähle ihn aus.

4. **Passwort eingeben**\
   Ist für Deinen Server ein Passwort gesetzt, wirst Du beim Beitreten danach gefragt.

## Direkt über die IP verbinden

Die Direktverbindung funktioniert unabhängig davon, ob Dein Server in der Serverliste auftaucht.

1. **Direktverbindung öffnen**\
   Wähle im Hauptmenü **Multiplayer: Direct Connect**.

2. **Serveradresse eintragen**\
   Trage die IP-Adresse und den **Game Port** Deines Servers ein, zum Beispiel:

   ```text
   169.254.169.254:27015
   ```

   > [!IMPORTANT]
   > Nutze hier den **Game Port**, nicht den Query Port. IP und Port entnimmst Du Deiner Verwaltung.

3. **Passwort eingeben**\
   Trage bei einem passwortgeschützten Server zusätzlich das Serverpasswort ein.

4. **Verbinden**\
   Bestätige die Eingabe, um dem Server beizutreten.

## Privater Server

Ob Dein Server öffentlich sichtbar ist, legst Du in der Verwaltung im **Config-Editor** im Bereich **Allgemein** mit dem Schalter **Privater Server** fest. Die Verwaltung schreibt den Wert bei jedem Start als `isPrivate` in die `servercfg.dat`, eine Änderung direkt in der Datei wird also überschrieben.

| Schalter | Bedeutung |
|----------|-----------|
| ausgeschaltet (Standard) | Der Server erscheint in der öffentlichen Serverliste |
| eingeschaltet | Der Server erscheint **nicht** in der Liste – Beitritt nur per Direktverbindung |

Nach einer Änderung startest Du Deinen Server neu.

> [!TIP]
> Ein privater Server ist der einfachste Weg für eine geschlossene Runde: Gib IP-Adresse und Game Port nur an die Spieler weiter, die beitreten sollen.

## Welche Ports nutzt Solace Crafting?

> [!NOTE]
> Ein Solace-Crafting-Server nutzt zwei Ports:
>
> | Konfigurationswert | Protokoll | Verwendung |
> |--------------------|-----------|------------|
> | `port` | TCP | Game Port – hierüber verbinden sich die Spieler |
> | `steamQueryPort` | UDP | Query Port – hierüber fragt Steam den Serverstatus ab |
>
> Welche Werte für Deinen Server gelten, siehst Du in der **Verwaltung**.

> [!WARNING]
> **Server wird nicht gefunden**\
> Erscheint Dein Server nicht in der Serverliste, prüfe zuerst, ob der Schalter **Privater Server** im **Config-Editor** ausgeschaltet ist und ob Du Deinen Server danach neu gestartet hast. Unabhängig davon erreichst Du Deinen Server jederzeit über die Direktverbindung mit IP-Adresse und Game Port.
