---
slug: "squaremap-einrichten"
language: "de"
title: "So richtest Du squaremap auf einem Minecraft Java Edition Server ein"
description: "squaremap auf einem Minecraft Java Edition Server einrichten"
tags: []
date: "2026-04-17"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "squaremap einrichten"
sort: 4
related: ["gameserver/minecraft/addons/setup-pl3xmap", "gameserver/minecraft/addons/setup-simple-voice-chat", "gameserver/minecraft/change-gamemode", "gameserver/minecraft/moderate-server"]
---

squaremap erstellt eine minimalistische 2D-Web-Karte Deines Minecraft-Servers. Die Karte wird im Vanilla-Stil gerendert und kann direkt im Browser geöffnet werden.

> [!WARNING]
> squaremap benötigt einen **eigenen Port** für den Webserver. Verwende **nicht** den **Spiel-Port** Deines Servers!

> [!NOTE]
> Diese Anleitung beschreibt die Plugin-Variante von squaremap für **Paper**- und **Purpur**-Server. Für Mod-Server gibt es squaremap auch als Mod, diese Variante deckt die Anleitung nicht ab.

> [!NOTE]
> Bist Du nicht Inhaber des Servers, brauchst Du im Team die Rechte **Plugins & Mods** und **Netzwerk ansehen**. Ohne sie sind die Einträge in der Seitenleiste ausgegraut.

## Schritt 1: Plugin installieren

1. **Plugin installieren**\
   Klicke in Deiner Verwaltung in der Seitenleiste auf **Plugins & Mods**. Auf einem Plugin-Server heißt die Seite **Plugins**. Gib im Feld **Suche** `squaremap` ein und klicke beim Ergebnis auf **Installieren**. Es öffnet sich das Fenster **Installieren**. Klicke dort erneut auf **Installieren**, um die Installation zu starten. Wie das genau geht, erfährst Du unter [Plugins installieren](/tutorials/gameserver/minecraft/install-plugins).

   ![Seite „Plugins“ mit dem Suchbegriff squaremap im Feld „Suche“ (1), die Quelle Modrinth ist gewählt, der Button „Installieren“ des Plugins squaremap (2)](images/01-squaremap-suchen.webp)

   Alternativ lädst Du [squaremap](https://modrinth.com/plugin/squaremap) für Deine Server-Version selbst herunter und legst die `.jar`-Datei in den `plugins`-Ordner.

2. **Server neu starten**\
   Starte Deinen Server neu, damit die Config-Dateien erstellt werden.

## Schritt 2: Freien Port heraussuchen

1. **Netzwerk öffnen**\
   Klicke in Deiner Verwaltung in der Seitenleiste auf **Netzwerk**. Dort findest Du eine Übersicht aller Ports Deines Servers.

2. **Port auswählen**\
   Wähle im Bereich **Frei nutzbare Ports** einen Port aus und notiere ihn Dir. Die Kacheln dort heißen **Zusätzlicher Port**. Eine Firewall-Freischaltung ist nicht erforderlich.

   ![Seite „Netzwerk“ mit dem Spiel-Port 169.254.169.254:25565 und drei Kacheln „Zusätzlicher Port“ unter „Frei nutzbare Ports“, die Kachel 169.254.169.254:25570 ist markiert](images/02-freier-port.webp)

> [!WARNING]
> Verwende **keinen** Port aus dem Bereich **Spiel-Ports**! Diese Ports nutzt Dein Spiel selbst. squaremap benötigt einen separaten Port.

> [!NOTE]
> Fehlt der Bereich **Frei nutzbare Ports**, sind Deinem Server keine zusätzlichen Ports zugewiesen. Mehr zu den Ports erfährst Du unter [Netzwerk und Ports verstehen](/tutorials/gameserver/understand-network-and-ports).

## Schritt 3: Config-Datei anpassen

1. **Config-Datei öffnen**\
   Klicke in Deiner Verwaltung in der Seitenleiste auf **Datei-Browser** und öffne die Datei `plugins/squaremap/config.yml`. Wie der Datei-Browser funktioniert, erfährst Du unter [Datei-Browser nutzen](/tutorials/gameserver/use-file-browser).

2. **Port-Abschnitt suchen**\
   Suche nach dem Abschnitt `internal-webserver`:

   ```yaml
   settings:
     internal-webserver:
       enabled: true
       bind: 0.0.0.0
       port: 8080
   ```

3. **Port ersetzen**\
   Ersetze `8080` mit Deinem gewählten Port aus Schritt 2.

4. **Änderungen speichern**\
   Speichere die Datei.

   ![Dialog „Datei bearbeiten“ mit der config.yml von squaremap, die Zeile port: 25570 unter internal-webserver (1) und der Button „Speichern“ (2) sind markiert](images/03-squaremap-config.webp)

## Schritt 4: Server neu starten

1. **Server neu starten**\
   Starte Deinen Server neu, damit die Änderungen übernommen werden.

2. **Karte aufrufen**\
   Ein Klick auf die Kachel des Ports auf der Seite **Netzwerk** kopiert Dir Adresse und Port. Setz im Browser `http://` davor:

   ```text
   http://DEINE_SERVER_ADRESSE:DEIN_PORT
   ```
