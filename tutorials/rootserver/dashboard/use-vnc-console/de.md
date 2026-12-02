---
slug: "vnc-konsole-nutzen"
language: "de"
title: "So nutzt Du die VNC-Konsole Deines Rootservers"
description: "Die VNC-Konsole Deines Rootservers öffnen und Dich damit auch ohne SSH anmelden, z.B. nach einer Aussperrung oder für eine Installation"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "rootserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "VNC-Konsole nutzen"
sort: 2
related: ["rootserver/dashboard/overview-and-power", "rootserver/dashboard/show-or-reset-root-password", "rootserver/dashboard/mount-iso-and-rescue", "rootserver/basic-configuration/secure-ssh-access"]
---

Mit der **Konsole** in der Verwaltung siehst Du den Bildschirm Deines Rootservers direkt im Browser und kannst ihn mit Tastatur und Maus bedienen, als säßest Du davor. Die Konsole nutzt VNC, ein Verfahren zur Fernsteuerung eines Bildschirms. Sie läuft über das Hostsystem und nicht über das Netzwerk Deines Servers, deshalb erreichst Du Deinen Server damit auch dann, wenn SSH nicht mehr funktioniert.

## Wann die Konsole hilft

- **Du hast Dich ausgesperrt**\
  Z.B. durch eine Firewall-Regel, eine fehlerhafte SSH-Konfiguration oder einen geänderten SSH-Port. Über die Konsole meldest Du Dich trotzdem an und machst die Änderung rückgängig.
- **Du installierst ein Betriebssystem von einem ISO**\
  Den Installer bedienst Du über die Konsole, siehe [ISO einhängen und Rescue-System nutzen](/tutorials/rootserver/dashboard/mount-iso-and-rescue).
- **Du willst sehen, was beim Start passiert**\
  Startet Dein Server nicht richtig, siehst Du in der Konsole die Meldungen beim Hochfahren.

## Konsole öffnen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Rootservers.

2. **Konsole starten**\
   Klicke in der Kopfzeile auf das Bildschirm-Symbol **Konsole**. Die Konsole öffnet sich in einem eigenen Browserfenster.

   ![Statusleiste eines Rootservers mit markiertem Bildschirm-Symbol „Konsole“](images/01-konsole-oeffnen.webp)

3. **Anmelden**\
   Klicke in das Konsolenfenster und melde Dich an. Unter Linux ist der Benutzer `root`, unter Windows `Administrator`. Das Passwort findest Du in der **Übersicht** unter **Root-Passwort**, siehe [Root-Passwort anzeigen oder neu setzen](/tutorials/rootserver/dashboard/show-or-reset-root-password).

> [!NOTE]
> Die Konsole öffnet sich als Pop-up-Fenster. Erscheint kein Fenster, erlaube in Deinem Browser Pop-ups für emeraldhost.de und klicke erneut auf **Konsole**.

> [!TIP]
> Die Tastatur Deines Servers ist auf das deutsche Layout eingestellt. Nutzt Du ein anderes Tastaturlayout, prüfe besonders bei Passwörtern mit Sonderzeichen, ob die richtigen Zeichen ankommen.

## Voraussetzungen und Grenzen

- Du brauchst im Team das Recht **VNC-Konsole**. Es gibt vollen Zugriff auf den Server, deshalb ist es im Team als „Voller Serverzugriff“ gekennzeichnet.
- Ist Dein Server gesperrt, ist das Symbol **Konsole** ausgegraut. Ist er abgelaufen, leitet Dich die Verwaltung zur **Übersicht** zurück, bis Du ihn verlängert hast.
- Die Konsole zeigt den Bildschirm Deines Servers. Sie ersetzt keine SSH-Verbindung für die tägliche Arbeit, siehe [Mit Deinem Linux Server verbinden](/tutorials/rootserver/linux/connect-to-linux-server).

## Fehlerbehebung

Siehst Du statt der Konsole die Meldung „Die VNC-Konsole ist gerade nicht erreichbar. Bitte versuche es in einem Moment erneut.“, hat das Hostsystem gerade nicht geantwortet. Schließe das Fenster und öffne die Konsole nach einem Moment erneut. Bleibt die Meldung, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).

> [!TIP]
> Hast Du Dich per SSH ausgesperrt, prüfe nach dem Login über die Konsole Deine SSH-Einstellungen. Wie Du den Zugang sicher einrichtest, erfährst Du unter [SSH-Zugang absichern](/tutorials/rootserver/basic-configuration/secure-ssh-access).
