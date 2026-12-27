---
slug: "netzwerk-und-ports-verstehen"
language: "de"
title: "So verstehst Du Netzwerk und Ports Deines Gameservers"
description: "Auf der Seite Netzwerk sehen, welche Ports Dein Gameserver hat, wofür sie da sind und wie Du die Adresse kopierst"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Netzwerk und Ports verstehen"
sort: 3
related: ["gameserver/server-overview-and-power", "gameserver/change-subdomain", "domains/connect-server-to-domain", "gameserver/use-config-editor"]
---

Auf der Seite **Netzwerk** siehst Du alle Ports, die für Deinen Gameserver reserviert sind, und kopierst die fertige Verbindungsadresse. Ein **Port** ist eine Nummer, die zusammen mit der IP-Adresse festlegt, welches Programm auf dem Server eine Verbindung annimmt. Die IP-Adresse ist sozusagen die Hausadresse Deines Servers, der Port die Wohnungstür.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 3:57](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=237s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

## Netzwerk öffnen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Netzwerk wählen**\
   Klicke in der linken Seitenleiste auf **Netzwerk**.

Bist Du nicht Inhaber des Teams, brauchst Du in Deiner Rolle das Recht **Netzwerk ansehen**. Ohne dieses Recht ist der Eintrag ausgegraut. Ist die Laufzeit Deines Servers abgelaufen, führt Dich die Verwaltung nur noch zur **Übersicht**.

> [!NOTE]
> Die Seite **Netzwerk** dient nur zum Ansehen. Ports hinzufügen, entfernen oder ändern kannst Du hier nicht.

## Was die Seite zeigt

Die Ports sind in zwei Bereiche aufgeteilt. Jeder Port erscheint als Kachel mit Namen und Adresse im Format `IP:Port`, z.B. `169.254.169.254:25565`.

### Spiel-Ports

„Diese Ports verwendet Dein Spiel automatisch. Nutze sie nicht für eigene Dienste.“

- Die erste Kachel ist immer der **Spiel-Port**, also der Standard-Port, über den sich Deine Spieler mit dem Server verbinden.
- Weitere Kacheln zeigen Ports, die Dein Spiel zusätzlich braucht. Ihr Name kommt vom Spiel. Neben dem Namen steht oft die Startvariable, über die das Spiel den Port bekommt. Auch die Kachel **Spiel-Port** trägt so ein Badge (`GAME PORT`).
- Bei manchen Ports zeigt ein Info-Symbol eine kurze Erklärung, wofür der Port da ist.

Bei manchen Spielen verbinden sich die Spieler nicht über den Spiel-Port, sondern über einen anderen Port. Diese Kachel trägt dann das Badge **Verbindungsport**. Genau diesen Port nutzt auch die Adresse in der Kopfzeile und in der **Übersicht**.

![Bereich „Spiel-Ports“ eines Enshrouded-Servers mit der Kachel „Spiel-Port“ (169.254.169.254:15636) und der markierten Kachel „Query Port“ mit dem Badge „Verbindungsport“ (169.254.169.254:15637)](images/02-verbindungsport.webp)

Unter den Kacheln kann ein Hinweis nach dem Muster „… wäre Port …, ist Deinem Server aber nicht zugewiesen.“ stehen. Dein Spiel würde diesen Port normalerweise zusätzlich nutzen, er gehört aber nicht zu Deinem Server und erscheint deshalb nicht als Kachel.

### Frei nutzbare Ports

„Diese Ports kannst Du für alles Mögliche verwenden, egal ob TCP oder UDP. Eine Firewall-Freischaltung ist nicht erforderlich.“

Diesen Bereich siehst Du nur, wenn Deinem Server zusätzliche Ports zugewiesen sind, die kein Spiel-Port sind. Jede Kachel heißt **Zusätzlicher Port**. Solche Ports kannst Du z.B. für ein Plugin oder Programm mit eigener Weboberfläche verwenden. Trag dazu die Portnummer in dessen Einstellungen ein.

Hat Dein Server gar keine Ports, zeigt die Seite **Keine Ports gefunden**.

## Welcher Port wofür

| Port | Wofür | Selbst nutzen? |
| ---- | ----- | -------------- |
| **Spiel-Port** | Darüber verbinden sich Deine Spieler, sofern keine Kachel als **Verbindungsport** markiert ist. | Nein, den belegt Dein Spiel. |
| **Verbindungsport** | Der Port, den Deine Spieler beim Verbinden angeben, falls er vom Spiel-Port abweicht. | Nein, den belegt Dein Spiel. |
| Weitere **Spiel-Ports** | Ports, die Dein Spiel zusätzlich nutzt. | Nein, sonst stört es Dein Spiel. |
| **Zusätzlicher Port** | Frei für Deine eigenen Dienste, TCP oder UDP. | Ja, außer die Kachel ist als **Verbindungsport** markiert. |

> [!WARNING]
> Belege keinen Spiel-Port mit einem eigenen Dienst, z.B. in einer Plugin-Konfiguration. Startet Dein Spiel danach nicht mehr oder sind Spieler nicht mehr erreichbar, stelle den Port in der Plugin-Konfiguration wieder um.

## Adresse kopieren

1. **Kachel wählen**\
   Suche auf der Seite **Netzwerk** die Kachel des Ports, den Du brauchst.

2. **Kopieren**\
   Klicke auf die Kachel. Die vollständige Adresse aus IP-Adresse und Port liegt jetzt in Deiner Zwischenablage.

   ![Seite „Netzwerk“ mit der Kachel „Spiel-Port“ (169.254.169.254:25565) unter „Spiel-Ports“ (1) und einem zusätzlichen Port unter „Frei nutzbare Ports“ (2)](images/01-netzwerk-ports.webp)

> [!TIP]
> Die Adresse für Deine Spieler kopierst Du am schnellsten direkt in der Kopfzeile Deines Servers. Wie das geht, erfährst Du unter [Übersicht und Start/Stopp](/tutorials/gameserver/server-overview-and-power).

## Ports in der Seitenleiste

Auch links oben in der Seitenleiste findest Du die wichtigsten Daten:

- Ganz oben steht die Adresse zum Verbinden. Ein Klick kopiert sie.
- **Zusätzliche Ports:** eine Liste mit dem **Game Port** an erster Stelle und den übrigen Ports Deines Spiels. Ein Klick auf eine Zeile kopiert nur die Portnummer.

![Seitenleiste mit der Adresse 169.254.169.254:25565 ganz oben (1) und der Liste „Zusätzliche Ports“ mit dem „Game Port“ an erster Stelle (2)](images/03-seitenleiste-ports.webp)

Das Info-Symbol neben **Zusätzliche Ports** erinnert Dich: „Bestimmte Spiele weichen vom üblichen Game Port ab. Prüfe vor dem Aufbau der Verbindung den korrekten Port.“

## Subdomain statt IP-Adresse

Statt IP-Adresse und Port kannst Du Deinen Spielern eine Subdomain geben, z.B. `play.emerald.game`. Sie ist leichter zu merken und bleibt gleich, wenn sich IP-Adresse und Port ändern, z.B. bei einem Wechsel der Performance-Klasse. Ob Deine Spieler mit der Subdomain noch einen Port brauchen, siehst Du in der Kopfzeile: Steht dort hinter der Subdomain ein Doppelpunkt mit Port, müssen sie ihn mit angeben.

Wie Du eine Subdomain anlegst oder änderst, erfährst Du unter [Subdomain ändern](/tutorials/gameserver/change-subdomain). Möchtest Du eine eigene Domain mit Deinem Server verbinden, hilft Dir [Server mit Domain verbinden](/tutorials/domains/connect-server-to-domain).

## Nächste Schritte

- [Übersicht und Start/Stopp](/tutorials/gameserver/server-overview-and-power)
- [Subdomain ändern](/tutorials/gameserver/change-subdomain)
- [Config-Editor nutzen](/tutorials/gameserver/use-config-editor)

Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
