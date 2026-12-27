---
slug: "uebersicht-starten-und-stoppen"
language: "de"
title: "So steuerst Du Deinen Rootserver: Übersicht, Start, Stopp und Neustart"
description: "Die Übersicht Deines Rootservers lesen, den Server starten, herunterfahren, hart stoppen oder neu starten und den Anzeigenamen ändern"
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
short_title: "Übersicht, Start und Stopp"
sort: 1
related: ["rootserver/dashboard/use-vnc-console", "rootserver/dashboard/show-or-reset-root-password", "rootserver/dashboard/reinstall-operating-system", "general/billing/renew-services"]
---

In der **Übersicht** Deines Rootservers siehst Du auf einen Blick, ob Dein Server läuft, wie stark er ausgelastet ist und was zuletzt mit ihm passiert ist. Oben rechts startest, stoppst und startest Du ihn neu. Diese Anleitung erklärt Dir die Übersicht und die Unterschiede zwischen den Aktionen, denn nicht jede Aktion beendet Deinen Server sauber.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 0:10](https://www.youtube.com/watch?v=w6-gGOYewME&t=10s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=w6-gGOYewME

## Übersicht öffnen

Öffne die Verwaltung Deines Rootservers. Du landest direkt in der **Übersicht**. In der linken Seitenleiste findest Du unter **Verwaltung** alle weiteren Bereiche, z.B. **Backups**, **Netzwerk**, **Firewall**, **ISO-Images**, **Geplante Aufgaben**, **Aktionen** und **Metriken**.

Ist ein Eintrag in der Seitenleiste ausgegraut, fehlt Dir im Team das passende Recht. Fährst Du mit der Maus darüber, siehst Du, welches Recht fehlt. Wie Rechte im Team vergeben werden, erfährst Du unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).

## Kopfzeile lesen

Die Kopfzeile steht auf jeder Seite der Verwaltung:

![Kopfzeile eines laufenden Rootservers mit markiertem Status „Läuft“ (1), der Server-ID (2) sowie IP-Adresse und Betriebssystem unter dem Namen (3)](images/01-kopfzeile.webp)

- **Status**\
  Links oben zeigt eine Markierung den aktuellen Zustand, z.B. **Läuft**, **Startet**, **Stoppt** oder **Offline**. Solange der Status noch abgefragt wird, steht dort **Lädt…**. Läuft gerade eine Wartung an Deinem Hostsystem und ist Dein Server dabei nicht erreichbar, zeigt die Markierung **Wartung**.
- **Server-ID**\
  Die Nummer mit # identifiziert Deinen Server. Ein Klick kopiert sie, z.B. für ein Support-Ticket.
- **Name, IP-Adresse und Betriebssystem**\
  Darunter stehen der Anzeigename, die Haupt-IP-Adresse (Klick kopiert sie) und das installierte Betriebssystem.
- **Symbole**\
  Über das Bildschirm-Symbol **Konsole** öffnest Du die VNC-Konsole, über das Blitz-Symbol **Ressourcen ändern** passt Du die Leistung an. Daneben findest Du **Verlängern**.

## Übersicht lesen

| Bereich | Was Du dort siehst |
| --- | --- |
| **Server Informationen** | **Status**, **Laufzeit** (wie lange der Server seit dem letzten Start läuft), **Betriebssystem**, **CPU-Typ**, **IP-Adresse**, **Standort**, **Root-Passwort** und **Läuft ab** |
| **Aktuelles Paket** | Dein gebuchtes Paket mit dem Button **Paket ändern** |
| **Ressourcennutzung** | Aktuelle Auslastung von CPU, RAM und **Speicher**, bei Paketen mit Traffic-Volumen auch den **Traffic** des laufenden Monats |
| **Aktionen** | Die letzten Aktionen an Deinem Server, mit dem Link **Alle anzeigen** |

Die Werte unter **Ressourcennutzung** aktualisieren sich automatisch, solange die Seite offen ist. Ist Dein Server gestoppt, stehen CPU, RAM und **Speicher** auf 0.

Ist der **Speicher** zu mindestens 95 % belegt, erscheint der Hinweis „Dein Speicherplatz ist voll!“ mit dem Button **Speicherplatz upgraden**.

> [!NOTE]
> Den belegten **Speicher** liest die Verwaltung über den QEMU Guest Agent aus. Das ist ein kleines Programm im Betriebssystem Deines Servers, über das die Verwaltung mit dem System spricht. Fehlt es, z.B. nach einer eigenen Installation von einem ISO, zeigt die Verwaltung beim Speicher 0 an.

Wann Dein Server abläuft und wie Du ihn verlängerst, erfährst Du unter [Dienste verlängern](/tutorials/general/billing/renew-services).

## Server starten, herunterfahren oder stoppen

Die Steuerung findest Du oben rechts in der Kopfzeile. Welcher Button erscheint, hängt vom Zustand Deines Servers ab:

| Button | Wann er erscheint | Was passiert |
| --- | --- | --- |
| **Starten** | Server ist offline | Der Server fährt hoch. Es gibt keine Rückfrage. |
| **Herunterfahren** | Server läuft | Das Betriebssystem bekommt das Signal zum sauberen Herunterfahren und beendet laufende Dienste selbst. |
| **Stop erzwingen** | Herunterfahren läuft, Server ist noch online | Der Server wird sofort ausgeschaltet, wie beim Ziehen des Netzsteckers. |

1. **Herunterfahren auswählen**\
   Klicke auf **Herunterfahren**. Es öffnet sich der Dialog **Herunterfahren bestätigen**.

   ![Buttons oben rechts eines laufenden Rootservers mit markiertem Button „Herunterfahren“ neben dem Dropdown „Aktionen“](images/02-herunterfahren.webp)

2. **Bestätigen**\
   Klicke im Dialog auf **Herunterfahren**. Der Server fährt jetzt sauber herunter.

3. **Bei Bedarf hart stoppen**\
   Reagiert das Betriebssystem nicht auf das Herunterfahren, bleibt der Server online und oben rechts erscheint **Stop erzwingen**. Klicke darauf und bestätige im Dialog **Stoppen erzwingen bestätigen**.

   ![Buttons oben rechts eines Rootservers, der noch herunterfährt, mit markiertem Button „Stop erzwingen“ an der Stelle von „Herunterfahren“](images/03-stop-erzwingen.webp)

> [!WARNING]
> **Stop erzwingen** beendet den Server sofort, ohne dass laufende Programme ihre Daten speichern können. Dabei kann es zu Datenverlust kommen. Nutze es nur, wenn das Herunterfahren hängt.

## Server neu starten

1. **Dropdown öffnen**\
   Klicke oben rechts auf das Dropdown **Aktionen**.

2. **Neustarten auswählen**\
   Wähle **Neustarten**. Der Eintrag erscheint nur, solange Dein Server läuft und gerade keine andere Aktion ausgeführt wird.

   ![Geöffnetes Dropdown „Aktionen“ eines laufenden Rootservers mit markiertem Eintrag „Neustarten“](images/04-aktionen-neustarten.webp)

3. **Bestätigen**\
   Klicke im Dialog **Neustarten bestätigen** auf **Neustarten**.

> [!IMPORTANT]
> **Neustarten** in der Verwaltung ist ein harter Neustart: Der Server wird sofort gestoppt und danach wieder gestartet, ohne dass das Betriebssystem sauber herunterfährt. Ungespeicherte Daten können dabei verloren gehen. Für einen sauberen Neustart führst Du ihn im System selbst aus, z.B. unter Linux mit `reboot`, oder Du klickst erst auf **Herunterfahren** und danach auf **Starten**.

> [!TIP]
> Hältst Du beim Klick die Umschalttaste (SHIFT) gedrückt, läuft die Aktion ohne Rückfrage und der Bestätigungsdialog wird übersprungen.

## Wann die Steuerung nicht verfügbar ist

Die Buttons sind ausgegraut oder ausgeblendet oder eine Aktion wird abgelehnt, wenn:

- Dein Server abgelaufen oder gesperrt ist. Dann öffnet sich automatisch der Dialog zum Verlängern.
- gerade eine Wartung an Deinem Hostsystem läuft. Der Tooltip zeigt dann „Wartung läuft gerade, Aktionen sind kurzzeitig nicht verfügbar.“
- gerade eine andere Aktion läuft, z.B. ein Backup oder eine Neuinstallation. Dann blendet die Verwaltung die Buttons aus, bis die Aktion abgeschlossen ist. Kommt eine Aktion trotzdem durch, erscheint die Meldung „Server nicht verfügbar“.
- Dir im Team das Recht **Starten & Stoppen** fehlt.

## Anzeigenamen ändern

Der Anzeigename ist der Name, unter dem Dein Server im Dashboard steht. Am Server selbst ändert sich dadurch nichts, auch nicht der Hostname.

1. **Dialog öffnen**\
   Klicke in der Kopfzeile auf den Namen Deines Servers oder öffne das Dropdown **Aktionen** und wähle **Anzeigename ändern**.

2. **Namen eingeben**\
   Trage im Feld **Anzeigename** den neuen Namen ein. Er muss zwischen 3 und 100 Zeichen lang sein.

3. **Speichern**\
   Klicke auf **Speichern**.

Dafür brauchst Du im Team das Recht **Anzeigename ändern**.

## Verlauf aller Aktionen ansehen

Klicke in der linken Seitenleiste auf **Aktionen**. Dort siehst Du alle Aktionen, die auf Deinem Server ausgeführt wurden, die neueste zuerst: z.B. **Start**, **Herunterfahren**, **Neustart**, **Neuinstallation** oder **Backup**. Zu jeder Aktion stehen der Status (**Abgeschlossen**, **Ausstehend**, **In Bearbeitung** oder **Fehlgeschlagen**), der Zeitpunkt und die **Dauer**.

Einträge vom Typ **Update** entstehen, wenn die Verwaltung die Konfiguration Deines Servers schreibt, z.B. nach einem neuen Root-Passwort.

## Metriken ansehen

Unter **Metriken** in der linken Seitenleiste siehst Du den Verlauf Deines Servers als Diagramme: **Rechenleistung (CPU)**, **Arbeitsspeicher (RAM)**, **Speicherplatz**, **Lesen und Schreiben** sowie **Datenverkehr**. Oben wählst Du den **Zeitraum** von **Stunde** bis **Jahr** und unter **Angezeigter Wert** zwischen **Durchschnitt**, **Höchstwert** und **Tiefstwert**. Dafür brauchst Du das Recht **Metriken**.

> [!TIP]
> Kommst Du per SSH nicht mehr auf Deinen Server, hilft Dir die VNC-Konsole weiter. Wie das geht, erfährst Du unter [VNC-Konsole nutzen](/tutorials/rootserver/dashboard/use-vnc-console). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
