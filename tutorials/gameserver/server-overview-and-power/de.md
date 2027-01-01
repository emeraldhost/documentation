---
slug: "uebersicht-und-start-stopp"
language: "de"
title: "So nutzt Du die Übersicht Deines Gameservers und startest oder stoppst ihn"
description: "Status und Adresse Deines Gameservers ablesen, ihn starten, stoppen oder neu starten und den Anzeigenamen ändern"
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
short_title: "Übersicht und Start/Stopp"
sort: 1
related: ["gameserver/understand-network-and-ports", "gameserver/use-console", "gameserver/change-subdomain", "gameserver/set-up-scheduled-tasks"]
---

Die **Übersicht** ist die Startseite der Verwaltung Deines Gameservers. Hier siehst Du auf einen Blick, ob Dein Server läuft, mit welcher Adresse sich Deine Spieler verbinden und wie lange er noch läuft. Über die Kopfzeile startest, stoppst und startest Du ihn neu.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 0:13](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=13s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

## Übersicht öffnen

Öffne die Verwaltung Deines Servers. Du landest automatisch in der **Übersicht**. Von jeder anderen Seite kommst Du über **Übersicht** in der linken Seitenleiste zurück.

Die Kopfzeile mit Status, Adresse und den Start-Buttons steht über jeder Seite der Verwaltung, nicht nur in der Übersicht.

## Status ablesen

Oben links in der Kopfzeile zeigt Dir eine farbige Anzeige, in welchem Zustand Dein Server gerade ist:

| Status | Bedeutung |
| ------ | --------- |
| **Läuft** | Dein Server ist gestartet, Spieler können sich verbinden. |
| **Startet** | Dein Server fährt gerade hoch. |
| **Stoppt** | Dein Server fährt gerade herunter. |
| **Offline** | Dein Server ist ausgeschaltet. |
| **Verbindet** | Die Verwaltung fragt den aktuellen Zustand noch ab, z.B. direkt nach dem Öffnen der Seite. |
| **Wartung** | Am Hostsystem Deines Servers, also dem physischen Rechner, auf dem er läuft, findet gerade eine Wartung statt. |
| **Abgelaufen** | Die Laufzeit Deines Servers ist vorbei. |
| **Gesperrt** | Dein Server wurde gesperrt. Unser Support hilft Dir weiter. |

![Kopfzeile eines laufenden Gameservers mit markiertem Status „Läuft“ (1), der Server-ID (2) und der Serveradresse 169.254.169.254:25565 unter dem Namen (3)](images/01-kopfzeile-status-adresse.webp)

Daneben steht die **Server-ID** mit vorangestelltem `#`. Klicke darauf, um sie zu kopieren. Die Server-ID hilft unserem Support, Deinen Server schnell zu finden.

## Serveradresse kopieren

Die Adresse, mit der sich Deine Spieler verbinden, steht in der Kopfzeile direkt unter dem Namen Deines Servers. Klicke darauf, um sie in die Zwischenablage zu kopieren:

- Hat Dein Server eine Subdomain, wird die Subdomain angezeigt (Tooltip **Subdomain kopieren**). Braucht Dein Spiel dafür einen Port, steht er mit Doppelpunkt dahinter.
- Ohne Subdomain siehst Du die IP-Adresse mit Port, z.B. `169.254.169.254:25565` (Tooltip **IP-Adresse und Port kopieren**).

IP-Adresse und Port findest Du außerdem in der **Übersicht** im Kasten **Server Informationen** in der Zeile **IP-Adresse** und links oben in der Seitenleiste, auch wenn Dein Server eine Subdomain hat.

Direkt nach der Installation oder nach einem Umzug hat Dein Server manchmal noch keine Adresse. Dann siehst Du **Adresse wird ermittelt …**. Kommt nach einer Weile keine Adresse, erscheint **Noch keine Adresse** mit dem Button **Erneut versuchen**.

> [!IMPORTANT]
> Bei einem Wechsel der Performance-Klasse, bei der Übernahme eines Test-Servers oder wenn wir Deinen Server auf ein anderes Hostsystem umziehen, ändern sich IP-Adresse und Port. Eine Subdomain zieht automatisch mit. Gib Deinen Spielern deshalb am besten die Subdomain, siehe [Subdomain ändern](/tutorials/gameserver/change-subdomain).

Welche weiteren Ports Dein Server hat, erfährst Du unter [Netzwerk und Ports verstehen](/tutorials/gameserver/understand-network-and-ports).

## Server starten, stoppen und neu starten

Die Buttons dafür stehen in der Kopfzeile rechts neben dem Namen Deines Servers, auf schmaleren Bildschirmen darunter. Es werden immer nur die Buttons angezeigt, die gerade passen: Ein laufender Server hat **Stoppen** und **Neustarten**, ein ausgeschalteter Server **Starten**.

| Button | Was passiert |
| ------ | ------------ |
| **Starten** | Startet Deinen Server sofort, ohne Rückfrage. |
| **Stoppen** | Fährt Deinen Server sauber herunter. Alle verbundenen Spieler werden getrennt. |
| **Neustarten** | Fährt Deinen Server sauber herunter und startet ihn direkt wieder. Der Betrieb wird kurz unterbrochen. |
| **Stoppen erzwingen** | Beendet Deinen Server sofort, ohne laufende Prozesse sauber herunterzufahren. |

So stoppst Du Deinen Server:

1. **Stoppen wählen**\
   Klicke in der Kopfzeile auf **Stoppen**. Es öffnet sich der Dialog **Stoppen bestätigen**.

2. **Bestätigen**\
   Klicke im Dialog auf **Stoppen**. Der Status wechselt auf **Stoppt** und danach auf **Offline**.

   ![Dialog „Stoppen bestätigen“ mit markiertem Button „Stoppen“](images/02-stoppen-bestaetigen.webp)

Genauso funktionieren **Neustarten** und **Stoppen erzwingen**, jeweils mit eigenem Bestätigungsdialog. Den Neustart findest Du zusätzlich als Symbol in der oberen Leiste.

> [!TIP]
> Hältst Du beim Klicken die Umschalttaste (SHIFT) gedrückt, wird die Aktion ohne Rückfrage ausgeführt.

### Wenn der Server nicht stoppt

Hängt Dein Server beim Herunterfahren, erscheint während des Status **Stoppt** an Stelle von **Stoppen** der Button **Stoppen erzwingen**. Du findest ihn außerdem jederzeit im Dropdown **Aktionen**.

![Kopfzeile eines Gameservers im Status „Stoppt“ (1) mit dem markierten Button „Stoppen erzwingen“ (2)](images/05-stoppen-erzwingen.webp)

> [!CAUTION]
> **Stoppen erzwingen** beendet Deinen Server sofort. Ungespeicherte Spielstände und Welten können dabei verloren gehen. Versuche immer zuerst **Stoppen** und warte einen Moment.

### Wann die Buttons gesperrt sind

- **Recht fehlt:** Bist Du nicht Inhaber des Teams, brauchst Du in Deiner Rolle das Recht **Starten & Stoppen**. Siehe [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).
- **Abgelaufen oder gesperrt:** **Starten** ist ausgegraut, ein Tooltip nennt den Grund. Einen abgelaufenen Server verlängerst Du über **Verlängern**, siehe [Server verlängern](/tutorials/gameserver/renew-server).
- **Wartung:** Während einer laufenden Wartung am Hostsystem sind die Buttons kurz gesperrt. Der Tooltip zeigt „Wartung läuft gerade, Aktionen sind kurzzeitig nicht verfügbar.“
- **Laufender Vorgang:** Speichert der Config-Editor gerade oder läuft ein Vorgang der Weltenverwaltung, sind **Starten** und **Neustarten** gesperrt, bis er fertig ist. **Stoppen** bleibt möglich.
- **Installation oder Umzug:** Während Dein Server installiert, neu installiert, aktualisiert, auf eine andere Instanz gewechselt oder umgezogen wird, siehst Du statt der Seite den Fortschritt, z.B. „Dein Server wird neu installiert“. Danach stehen die Buttons wieder bereit.

## Server Informationen

Im Kasten **Server Informationen** der **Übersicht** findest Du die wichtigsten Daten. Welche Zeilen erscheinen, hängt vom Spiel und von Deinem Server ab:

| Zeile | Inhalt |
| ----- | ------ |
| **Status** | Derselbe Status wie in der Kopfzeile. |
| **Klasse** | Die Performance-Klasse Deines Servers. Über **Mehr Leistung?** vergleichst Du sie mit der nächsten, siehe [Performance-Klasse wechseln](/tutorials/gameserver/change-performance-class). |
| **Laufzeit** | Wie lange Dein Server seit dem letzten Start läuft. |
| **Version** | Die Spielversion, sobald Dein Server sie meldet. Bei Minecraft änderst Du sie hier über das Stift-Symbol. |
| **Spieler** | Wie viele Spieler gerade online sind, bei Spielen mit Spielerabfrage. |
| **IP-Adresse** | IP-Adresse und Port zum Verbinden, per Klick kopierbar. |
| **Subdomain** | Die Subdomain Deines Servers, mit Symbolen zum Bearbeiten und Entfernen. |
| **Standort** | Der Standort Deines Servers mit Land. |
| **Läuft ab** | Wann Deine Laufzeit endet. Ein Klick öffnet die Verlängerung. |

![Karte „Server Informationen“ eines laufenden Gameservers mit markiertem Status „Läuft“ (1) und der IP-Adresse mit Port (2); darunter die Box „Automatische Verlängerung“ mit dem Status „Inaktiv“](images/03-server-informationen.webp)

Darunter steht der Schalter **Automatische Verlängerung**. Wie sie funktioniert, erfährst Du unter [Server verlängern](/tutorials/gameserver/renew-server).

Zeigt die Kopfzeile statt der Spielerzahl „Spieler: nicht abrufbar“, konnte die Spielerzahl gerade nicht abgefragt werden. Dein Server kann trotzdem laufen.

## Weitere Kästen der Übersicht

- **Aktuelle Instanz:** welches Spiel gerade aktiv ist, mit **Alle Instanzen anzeigen**. Mehr dazu unter [Instanzen nutzen](/tutorials/gameserver/use-instances).
- **Ressourcennutzung:** die aktuelle Auslastung von Prozessor, Arbeitsspeicher und Speicherplatz im Vergleich zu Deinen Grenzen. Ist Dein Server aus, steht dort **Server ist offline**. Wird der Speicherplatz knapp, erscheint **Dein Speicherplatz ist fast voll** mit dem Button **Speicherplatz erweitern**.
- **Gerade online:** bei Spielen, die Spielernamen melden, die Spieler, die gerade verbunden sind.
- **Live Konsole:** die Ausgabe Deines Servers in Echtzeit. Wie Du Befehle sendest, erfährst Du unter [Konsole nutzen](/tutorials/gameserver/use-console).

## Empfehlungen in der Übersicht

Über der **Live Konsole** schlägt Dir die Übersicht einen **Neustart alle 6 Stunden** vor, solange Dein Server noch keinen geplanten Neustart hat. Ein regelmäßiger Neustart gibt Arbeitsspeicher frei.

- Mit **Anlegen** wird die geplante Aufgabe sofort erstellt. Sie läuft nur, wenn Dein Server gerade an ist.
- Mit **Anpassen** öffnest Du die Seite **Geplante Aufgaben** mit diesen Werten und kannst sie vorher ändern, siehe [Geplante Aufgaben einrichten](/tutorials/gameserver/set-up-scheduled-tasks).
- Mit dem Kreuz blendest Du den Hinweis aus.

![Empfehlung „Neustart alle 6 Stunden“ in der Übersicht mit den markierten Buttons „Anlegen“ und „Anpassen“](images/06-empfehlung-neustart.webp)

Kommt Dein Server an seine Grenzen, zeigt Dir die Verwaltung zusätzlich Empfehlungen, z.B. für mehr Arbeitsspeicher, mehr Speicherplatz oder eine schnellere Klasse. Mit **Ausblenden** blendest Du eine Empfehlung aus. Buchen kann nur der Inhaber des Teams. Als Mitglied siehst Du **Nur der Inhaber kann ändern** und kannst die Änderung über **Dem Inhaber vorschlagen** weitergeben.

## Anzeigenamen ändern

Der Anzeigename ist der Name, unter dem Dein Server im Dashboard steht. Im Spiel ändert sich dadurch nichts. Den Servernamen im Spiel stellst Du im [Config-Editor](/tutorials/gameserver/use-config-editor) oder in den Dateien Deines Spiels ein.

1. **Dialog öffnen**\
   Öffne das Dropdown **Aktionen** und wähle **Anzeigename ändern**. Alternativ klickst Du in der Kopfzeile auf den Namen Deines Servers.

   ![Geöffnetes Dropdown „Aktionen“ in der Kopfzeile mit markiertem Eintrag „Anzeigename ändern“](images/04-aktionen-anzeigename-aendern.webp)

2. **Namen eintragen**\
   Trag im Feld **Anzeigename** den neuen Namen ein. Er muss zwischen 3 und 100 Zeichen lang sein.

3. **Speichern**\
   Klicke auf **Speichern**.

Dafür brauchst Du das Recht **Anzeigename ändern**. Bei einem abgelaufenen oder gesperrten Server lässt sich der Name nicht ändern.

## Änderungen nachvollziehen

Ein eigenes Protokoll pro Server gibt es nicht. Viele Änderungen an Deinem Server landen aber in der **Team-Aktivität** Deines Teams, z.B. bearbeitete, hochgeladene oder gelöschte Dateien, Änderungen im Config-Editor, an geplanten Aufgaben, an der Subdomain, an Welten und an Spielern. Du öffnest sie auf der Teamseite über **Aktivität**. Dafür brauchst Du das Recht **Teamaktivität ansehen**. Mehr dazu unter [Teams erstellen und wechseln](/tutorials/general/teams/create-and-switch-teams).

## Nächste Schritte

- [Netzwerk und Ports verstehen](/tutorials/gameserver/understand-network-and-ports)
- [Konsole nutzen](/tutorials/gameserver/use-console)
- [Geplante Aufgaben einrichten](/tutorials/gameserver/set-up-scheduled-tasks)
- [Fehlermeldungen beim Serverstart verstehen](/tutorials/gameserver/understand-startup-errors)

Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
