---
slug: "server-beitreten"
language: "de"
title: "So trittst Du Deinem Space Station 14 Server bei"
description: "Einem Space Station 14 Server beitreten"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["space-station-14"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server beitreten"
sort: 3
related: ["gameserver/space-station-14/add-admin", "gameserver/space-station-14/create-backup", "gameserver/space-station-14/kick-ban-players"]
---

Space Station 14 wird ausschließlich über den offiziellen **SS14-Launcher** gespielt. Einen Beitritt über Steam oder ein spielinternes Verbindungsfenster gibt es nicht. Im Launcher hast Du zwei Möglichkeiten: die Serverliste oder die Direktverbindung über **Direct Connect To Server**.

## Verbindungsdaten finden

> [!IMPORTANT]
> Die IP-Adresse und den **Port** Deines Servers findest Du in der **Verwaltung** Deines Servers. Space Station 14 nutzt für das Spiel und für die Statusabfrage dieselbe Portnummer, einen separaten Query Port gibt es nicht. Trage im Launcher immer die dort angezeigten Werte ein und verlasse Dich nicht auf den Standardport `1212`.

## Direkt verbinden

Die Direktverbindung ist der zuverlässigste Weg auf Deinen Server, weil sie nicht davon abhängt, ob Dein Server in der öffentlichen Serverliste auftaucht.

1. **Launcher starten**\
   Starte den SS14-Launcher und melde Dich mit Deinem SS14-Konto an.

2. **Direktverbindung öffnen**\
   Klicke auf **Direct Connect To Server**.

3. **Serveradresse eintragen**\
   Trage die IP-Adresse und den Port Deines Servers ein, getrennt durch einen Doppelpunkt:

   ```text
   <IP-Adresse>:<Port>
   ```

   > [!NOTE]
   > Ein Schema musst Du nicht angeben – der Launcher ergänzt automatisch `ss14://`. Läuft Dein Server hinter HTTPS, kannst Du stattdessen `ss14s://` voranstellen. Eine IPv6-Adresse gehört in eckige Klammern, zum Beispiel `[fd11:5ee:beef::1]`.

4. **Verbinden**\
   Bestätige die Eingabe. Der Launcher lädt den passenden Client-Inhalt Deines Servers automatisch herunter und startet das Spiel.

5. **Server merken**\
   Über **Add Favorite** legst Du den Server dauerhaft im Launcher ab und musst die Adresse nicht erneut eintippen.

## Über die Serverliste

Ob Dein Server in der öffentlichen Serverliste (Hub) auftaucht, legst Du im **Config-Editor** fest. Nach der Installation ist die Eintragung **eingeschaltet**.

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor öffnen**\
   Navigiere zum **Config-Editor**.

3. **Eintragung prüfen**\
   Prüfe im Bereich **Allgemein**, ob der Schalter **Im Hub anzeigen** eingeschaltet ist. Für den Hub gelten dann die Hub-Regeln von Space Wizards.

   Optional trägst Du im Feld **Hub-Tags** kommagetrennte Stichworte ein, nach denen Spieler im Hub filtern, zum Beispiel `lang:de,region:eu_w,rp:low`. Einen Link zu Deinem Discord trägst Du im **Expertenmodus** im Feld **Discord-Link** ein.

4. **Server neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

5. **Server suchen**\
   Suche im Launcher in der Serverliste nach dem Namen Deines Servers.

> [!IMPORTANT]
> Bei jedem Serverstart schreibt die Verwaltung den Schalter **Im Hub anzeigen** als `advertise` in den Abschnitt `[hub]` der `server_config.toml`. Änderst Du `advertise` direkt in der Datei, wird der Wert beim nächsten Start überschrieben.

> [!WARNING]
> **Server erscheint nicht in der Liste**\
> Steht in der Server-Konsole eine Meldung wie `[ERRO] hub: Error status while advertising server: [UnprocessableEntity] "Unable to contact status address"`, konnte der Hub Deinen Server nicht erreichen. Prüfe dann, ob Dein Server läuft. Bis zur Klärung erreichst Du Deinen Server jederzeit über die Direktverbindung.

## Welche Ports nutzt Space Station 14?

> [!NOTE]
> Ein Space-Station-14-Server nutzt eine Portnummer für zwei Protokolle:
>
> | Protokoll | Verwendung |
> |-----------|------------|
> | UDP | Übertragung der Spieldaten (Konfigurationswert `port` im Abschnitt `[net]`) |
> | TCP | Status-Schnittstelle, die der Launcher und die Serverliste abfragen. Ohne eigenen Wert für `bind` im Abschnitt `[status]` nutzt sie automatisch dieselbe Portnummer wie das Spiel. |
>
> Die Adresse, die Du im Launcher einträgst, spricht zuerst die Status-Schnittstelle an. Die Spielverbindung über UDP leitet der Launcher daraus ab. Den Port legt EmeraldHost fest: Die Verwaltung schreibt ihn bei jedem Start als `port` in die `server_config.toml`, Du kannst ihn nicht ändern.
