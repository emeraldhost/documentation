---
slug: "iso-einhaengen-und-rescue-system"
language: "de"
title: "So hängst Du ein ISO ein und nutzt ein Rescue-System auf Deinem Rootserver"
description: "Ein ISO-Image an Deinen Rootserver anhängen, davon starten, ein Rescue-System nutzen oder ein eigenes Betriebssystem installieren"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
cta: "rootserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "ISO und Rescue-System"
sort: 12
related: ["rootserver/dashboard/use-vnc-console", "rootserver/dashboard/reinstall-operating-system", "rootserver/dashboard/overview-and-power", "rootserver/dashboard/create-and-restore-backups"]
---

Unter **ISO-Images** hängst Du ein ISO-Image an ein virtuelles Laufwerk Deines Rootservers, so als würdest Du eine CD oder DVD einlegen. Ein ISO-Image ist eine Datei mit dem Inhalt eines solchen Datenträgers. Damit installierst Du ein eigenes Betriebssystem oder startest ein Rescue-System: Das ist ein Notfallsystem, das direkt vom ISO läuft, ohne Dein installiertes System zu starten, z.B. um Dateien zu retten oder eine Fehlkonfiguration zu reparieren.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 2:32](https://www.youtube.com/watch?v=w6-gGOYewME&t=152s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=w6-gGOYewME

## Voraussetzungen

- Du brauchst im Team das Recht **ISO-Images**.
- Dein Server ist nicht abgelaufen oder gesperrt.
- Um das gestartete ISO zu bedienen, brauchst Du die VNC-Konsole und dafür das Recht **VNC-Konsole**, siehe [VNC-Konsole nutzen](/tutorials/rootserver/dashboard/use-vnc-console).

## Seite ISO-Images im Überblick

Öffne die Verwaltung Deines Rootservers und klicke in der linken Seitenleiste auf **ISO-Images**.

- **Gemountete ISOs**\
  Dein Server hat zwei virtuelle Laufwerke, **SATA0** und **SATA1**. Für jedes siehst Du, ob es **Leer** ist oder welches ISO eingehängt ist.
- **Verfügbare ISOs**\
  Die Tabelle listet alle ISO-Images mit **ISO**, **Kategorie** und Status. Über **ISOs durchsuchen...** findest Du ein bestimmtes ISO schnell.

Die Auswahl ist fest vorgegeben. Ein eigenes ISO hochladen kannst Du nicht. Du findest dort z.B. Installationsmedien für Linux, BSD und Windows, Rescue-Systeme wie SystemRescue und Grml sowie die VirtIO-Treiber für Windows.

## Wann eine Änderung wirkt

Wichtig vorab: Ein Server, der gerade läuft, übernimmt ein eingehängtes oder ausgehängtes ISO erst, wenn er über die Verwaltung gestoppt und wieder gestartet wird. Ein Neustart aus dem Betriebssystem heraus genügt nicht. Ist der Server beim Einhängen gestoppt, wirkt die Änderung sofort.

Solange ein ISO eingehängt ist, startet Dein Server von diesem ISO und nicht von seiner Festplatte. Deshalb gehört zu jeder Nutzung auch das Aushängen am Ende.

## ISO einhängen und davon starten

1. **Server herunterfahren**\
   Klicke oben rechts auf **Herunterfahren** und bestätige. Warte, bis der Status **Offline** zeigt. Wie das genau geht, steht unter [Übersicht, Start und Stopp](/tutorials/rootserver/dashboard/overview-and-power).

2. **ISO auswählen**\
   Klicke in der Seitenleiste auf **ISO-Images** und suche in **Verfügbare ISOs** das gewünschte ISO.

3. **Einhängen**\
   Klicke in der Zeile auf **Einhängen**. Das ISO landet automatisch auf dem ersten freien Laufwerk und Du siehst die Meldung „ISO eingehängt“.

   ![Bereich „Verfügbare ISOs“ mit der Suche nach SystemRescue (1) und markiertem Button „Einhängen“ in der Zeile des ISOs (2)](images/01-iso-einhaengen.webp)

4. **Server starten**\
   Klicke oben rechts auf **Starten**. Dein Server startet jetzt vom ISO.

5. **Konsole öffnen**\
   Klicke in der Kopfzeile auf das Bildschirm-Symbol **Konsole**. Dort bedienst Du das gestartete ISO.

> [!NOTE]
> Hängst Du ein ISO ein, während der Server läuft, weist Dich die Meldung darauf hin: „Der Server übernimmt das erst beim nächsten Stopp und Start; ein Neustart von innen genügt nicht.“ Stoppe und starte den Server dann über die Verwaltung. Auch **Neustarten** im Dropdown **Aktionen** stoppt und startet den Server, das zählt ebenfalls.

## Rescue-System nutzen

Ein Rescue-System hilft, wenn Dein Server nicht mehr startet oder Du nicht mehr hineinkommst.

1. **Rescue-ISO einhängen**\
   Hänge wie oben beschrieben ein Rescue-System ein, z.B. SystemRescue oder Grml. Du findest sie in der **Kategorie** `rescue`.

2. **Vom ISO starten**\
   Starte den Server und öffne die **Konsole**. Das Rescue-System startet statt Deines installierten Systems.

3. **Reparieren**\
   Im Rescue-System kannst Du die Festplatte Deines Servers einbinden, Dateien sichern oder Konfigurationsdateien korrigieren. Wie das im Einzelnen geht, beschreibt die Dokumentation des jeweiligen Rescue-Systems.

4. **Zurück zum normalen System**\
   Hänge das ISO aus (siehe unten) und stoppe und starte den Server über die Verwaltung. Danach startet er wieder von seiner Festplatte.

## Eigenes Betriebssystem installieren

1. **Installations-ISO einhängen**\
   Hänge bei gestopptem Server das Installationsmedium ein.

2. **Bei Windows die Treiber dazunehmen**\
   Für eine Windows-Installation hängst Du zusätzlich ein ISO mit den VirtIO-Treibern ein, Du findest es in der **Kategorie** `drivers`. Beide Laufwerke sind dann belegt. Der Server startet trotzdem vom Windows-Installer.

3. **Installieren**\
   Starte den Server, öffne die **Konsole** und folge dem Installer. Die IP-Adresse und das Gateway Deines Servers findest Du in der Seitenleiste unter **Netzwerk**. Fehlt Dir für den Installer eine Angabe, z.B. die Netzmaske, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).

4. **ISO aushängen**\
   Hänge nach der Installation alle ISOs aus und stoppe und starte den Server über die Verwaltung. Sonst startet er wieder den Installer.

> [!CAUTION]
> Installierst Du ein Betriebssystem auf die Festplatte Deines Servers, werden die bisherigen Daten dabei überschrieben. Erstelle vorher ein Backup, siehe [Backups erstellen und wiederherstellen](/tutorials/rootserver/dashboard/create-and-restore-backups).

> [!IMPORTANT]
> Einem selbst installierten System fehlen zunächst die Helfer, über die die Verwaltung mit Deinem Server spricht, z.B. der QEMU Guest Agent. Dann funktioniert **Passwort neu generieren** nicht, die **Ressourcennutzung** zeigt beim **Speicher** 0 an und das **Root-Passwort** aus der Verwaltung sowie Deine SSH-Schlüssel werden nicht automatisch übernommen. Möchtest Du zurück zu einem von uns vorbereiteten System, nutze [Betriebssystem neu installieren](/tutorials/rootserver/dashboard/reinstall-operating-system).

## ISO aushängen

1. **Aushängen wählen**\
   Klicke unter **Gemountete ISOs** beim betreffenden Laufwerk auf **Aushängen**.

   ![Die beiden Laufwerke unter „Gemountete ISOs“: SystemRescue 12.01 auf SATA0 mit markiertem Button „Aushängen“, SATA1 ist leer](images/02-iso-aushaengen.webp)

2. **Bestätigen**\
   Bestätige im Dialog **ISO aushängen** mit **Aushängen**.

3. **Server stoppen und starten**\
   Lief der Server dabei, weist Dich die Meldung darauf hin, dass ein Stopp und Start nötig ist. Stoppe und starte ihn über die Verwaltung, damit er wieder von seiner Festplatte startet.

## Fehlermeldungen

| Meldung | Bedeutung |
| --- | --- |
| „Kein freies Laufwerk“ | Beide Laufwerke sind belegt. Hänge zuerst ein ISO aus. |
| „ISO nicht verfügbar“ | Dieses ISO wird nicht mehr angeboten und kann nicht eingehängt werden. |
| „ISO konnte nicht eingehängt werden“ | Das Einhängen hat nicht geklappt, z.B. weil dasselbe ISO schon eingehängt ist. |
| „Server nicht verfügbar“ | Gerade läuft eine andere Aktion. Versuche es nach deren Abschluss erneut. |

> [!TIP]
> Möchtest Du nur ein frisches System aus unserer Auswahl, geht das ohne ISO schneller über [Betriebssystem neu installieren](/tutorials/rootserver/dashboard/reinstall-operating-system). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
