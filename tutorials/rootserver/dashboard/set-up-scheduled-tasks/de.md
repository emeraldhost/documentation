---
slug: "geplante-aufgaben-einrichten"
language: "de"
title: "So richtest Du geplante Aufgaben für Deinen Rootserver ein"
description: "Automatische Backups, Starts, Stopps und Neustarts für Deinen Rootserver planen und verwalten"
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
short_title: "Geplante Aufgaben"
sort: 10
related: ["rootserver/dashboard/create-and-restore-backups", "rootserver/dashboard/overview-and-power", "rootserver/tips-troubleshooting/create-cronjobs", "rootserver/dashboard/change-resources-and-addons"]
---

Unter **Geplante Aufgaben** in der Verwaltung Deines Rootservers lässt Du Deinen Server Dinge automatisch erledigen, z.B. jede Nacht ein Backup erstellen oder zu festen Zeiten starten und stoppen. Du legst fest, was passieren soll, wie oft und zu welcher Uhrzeit, und kannst jede Aufgabe jederzeit pausieren, ändern oder sofort ausführen.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 2:58](https://www.youtube.com/watch?v=w6-gGOYewME&t=178s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=w6-gGOYewME

> [!NOTE]
> Geplante Aufgaben in der Verwaltung steuern den Server von außen, z.B. Starten, Stoppen und Backups. Willst Du Befehle oder Skripte innerhalb Deines Betriebssystems zeitgesteuert ausführen, nutze Cronjobs, siehe [Cronjobs erstellen](/tutorials/rootserver/tips-troubleshooting/create-cronjobs).

## Voraussetzungen

- Für die Seite brauchst Du im Team das Recht **Geplante Aufgaben**.
- Zusätzlich brauchst Du für jede Aktion das passende Recht: **Starten & Stoppen** für Start, Stopp, Neustart und Stoppen erzwingen, **Backups** für Backups. Aktionen, für die Dir das Recht fehlt, stehen Dir im Dialog nicht zur Auswahl.
- Ist Dein Server abgelaufen, ist die Seite nicht erreichbar. Ist er gesperrt, kannst Du keine Aufgaben anlegen.

Wie viele Aufgaben Du anlegen kannst, hängt von Deinem Paket ab. Neben der Überschrift **Geplante Aufgaben** siehst Du, wie viele Plätze noch frei sind. Sind alle belegt und bietet Dein Paket mehr Plätze an, sehen Team-Inhaber statt **Zeitplan erstellen** den Button **Mehr Plätze buchen**.

## Verfügbare Aktionen

| Aktion | Was passiert |
| --- | --- |
| **Start** | Startet den Server, wenn er aus ist. |
| **Stopp** | Fährt den Server sauber herunter. Optional mit **Nach Timeout hart stoppen**. |
| **Neustart** | Stoppt den Server hart und startet ihn wieder. |
| **Backup** | Erstellt ein Backup des Servers. |
| **Stoppen erzwingen** | Schaltet den Server sofort ab, ohne sauberes Herunterfahren. Ungespeicherte Daten gehen dabei verloren. |

> [!WARNING]
> Der Hinweis im Dialog beschreibt **Neustart** als sauberes Herunterfahren mit anschließendem Start. Beim Rootserver ist der Neustart aber hart: Der Server wird gestoppt, ohne dass das Betriebssystem sauber herunterfährt. Ungespeicherte Daten können dabei verloren gehen. Brauchst Du einen sauberen Neustart, plane eine Aufgabe **Stopp** und eine spätere Aufgabe **Start**.

### Stopp mit Zeitlimit

**Stopp** schickt Deinem Betriebssystem das Signal zum Herunterfahren. Reagiert das System nicht darauf oder dauert es zu lange, bleibt der Server an. Aktivierst Du **Nach Timeout hart stoppen**, wird der Server nach 120 Sekunden automatisch hart gestoppt, falls er bis dahin nicht aus ist.

## Geplante Aufgabe erstellen

1. **Geplante Aufgaben öffnen**\
   Öffne die Verwaltung Deines Rootservers und klicke in der linken Seitenleiste auf **Geplante Aufgaben**.

2. **Zeitplan erstellen**\
   Klicke auf **Zeitplan erstellen**. Es öffnet sich der Dialog **Zeitplan erstellen** mit dem Schritt **Aktion**.

   ![Seite „Geplante Aufgaben“ mit der Anzeige „noch 20 von 20 Aufgaben möglich“ und markiertem Button „Zeitplan erstellen“](images/01-zeitplan-erstellen.webp)

3. **Aktion wählen**\
   Wähle unter **Aktion**, was automatisch passieren soll. Der **Name** wird aus Aktion und Zeitplan vorgeschlagen, Du kannst ihn ändern. Je nach Aktion erscheinen weitere Optionen, z.B. **Nach Timeout hart stoppen** bei **Stopp**.

4. **Bedingung festlegen**\
   Ist **Nur wenn der Server läuft** aktiviert, wird dieser Lauf übersprungen, wenn Dein Server aus ist. Für die Aktion **Start** lässt Du diese Option aus. Klicke anschließend auf **Weiter**.

   ![Dialog „Zeitplan erstellen“ im Schritt „Aktion“ mit der Auswahl „Aktion“ (Start, Stopp, Neustart, Backup, Stoppen erzwingen) (1) und dem aktivierten Schalter „Nur wenn der Server läuft“ (2)](images/02-zeitplan-aktion.webp)

5. **Zeitplan festlegen**\
   Wähle im Schritt **Zeitplan** oben, wann die Aufgabe läuft: zu einer **Uhrzeit**, alle paar **Minuten** oder **Stunden** oder **Monatlich**. Bei **Uhrzeit** stellst Du unter **Um** die Uhrzeit minutengenau ein und wählst unter **An diesen Tagen** die Tage aus (**Täglich**, **Werktags**, **Wochenende** oder einzelne Wochentage). Bei **Minuten** und **Stunden** beschränkst Du die Aufgabe mit **Nur in einem Zeitfenster** auf einen Zeitraum in vollen Stunden. Klicke anschließend auf **Weiter**.

   ![Dialog „Zeitplan erstellen“ im Schritt „Zeitplan“ mit der Auswahl Uhrzeit, Minuten, Stunden oder Monatlich, gewählt ist „Uhrzeit“ (1), der Uhrzeit 04:00 unter „Um“ (2) und den Wochentagen unter „An diesen Tagen“ (3)](images/03-zeitplan-wiederholung.webp)

6. **Zeitplan speichern**\
   Prüfe im Schritt **Übersicht** die Aktion, den Zeitplan und die nächsten Läufe und klicke auf **Zeitplan speichern**. Die Aufgabe ist sofort aktiv.

   ![Dialog „Zeitplan erstellen“ im Schritt „Übersicht“ mit Aktion und Zeitplan, markiert ist „Die nächsten Läufe“ (1), darunter der Button „Zeitplan speichern“](images/04-zeitplan-uebersicht.webp)

Alle Uhrzeiten gelten in Deiner Zeitzone. Welche das ist, zeigt Dir der Dialog an.

> [!NOTE]
> **Mindestabstände**\
> Backups laufen höchstens einmal pro Stunde, Neustarts höchstens alle 30 Minuten, Start, Stopp und Stoppen erzwingen höchstens alle 15 Minuten. Kürzere Abstände lassen sich im Dialog nicht auswählen.

## Automatische Backups

Für Backups gilt zusätzlich:

- **Backup-Plätze:** Beim Anlegen der Aufgabe siehst Du, wie viele Deiner Backup-Plätze schon belegt sind.
- **Alte Backups automatisch löschen:** Ist diese Option aktiv und sind alle Plätze belegt, wird das älteste nicht gesperrte Backup gelöscht, sobald das neue fertig ist. Gesperrte Backups werden nie gelöscht. Bei einer neuen Aufgabe ist die Option voreingestellt.
- **Ohne automatisches Löschen:** Sind alle Plätze belegt, wird kein neues Backup erstellt und der Lauf schlägt fehl.
- **Name in der Liste:** Automatische Backups heißen auf der Seite **Backups** „Schedule:“ gefolgt vom Namen der Aufgabe.

![Dialog „Zeitplan erstellen“ mit der Aktion „Backup“, darunter die Anzeige „Backup-Plätze 3 von 5 belegt“ (1) und der aktivierte Schalter „Alte Backups automatisch löschen“ (2)](images/05-backup-aufgabe.webp)

Die Wartezeit von 15 Minuten zwischen zwei manuellen Backups gilt für geplante Backups nicht. Wie Du Backups sperrst und wiederherstellst, erfährst Du unter [Backups erstellen, wiederherstellen und sperren](/tutorials/rootserver/dashboard/create-and-restore-backups).

> [!TIP]
> Falls unten auf der Seite **Vorlagen** angezeigt werden, kannst Du damit gängige Aufgaben mit wenigen Klicks anlegen.

## Beispiel: Nächtliches Backup mit sauberem Neustart

1. **Backup planen**\
   Lege eine Aufgabe mit der Aktion **Backup** an. Wähle im Schritt **Zeitplan** **Uhrzeit**, unter **An diesen Tagen** **Täglich** und unter **Um** 03:00. Lass **Alte Backups automatisch löschen** aktiviert.

2. **Herunterfahren planen**\
   Lege eine Aufgabe mit der Aktion **Stopp** an, die auf dieselbe Weise täglich um 04:00 läuft, und aktiviere **Nach Timeout hart stoppen**.

3. **Start planen**\
   Lege eine Aufgabe mit der Aktion **Start** an, die täglich um 04:15 läuft. **Nur wenn der Server läuft** lässt Du hier aus.

Plane zwischen Backup und Stopp genug Zeit ein, damit das Backup fertig ist. Läuft zu einem geplanten Zeitpunkt noch ein anderer Zeitplan für diesen Server, wird der Lauf übersprungen. Über **Verlauf anzeigen** siehst Du dann den Status **Übersprungen**.

## Aufgaben verwalten

Auf der Seite **Geplante Aufgaben** siehst Du alle Aufgaben mit **Häufigkeit**, **Nächste Ausführung**, **Status** und **Letzte Ausführung**. Über das Menü jeder Zeile stehen Dir diese Aktionen zur Verfügung:

| Aktion | Beschreibung |
| --- | --- |
| **Jetzt ausführen** | Führt die Aufgabe sofort einmal aus, unabhängig vom Zeitplan. |
| **Verlauf anzeigen** | Zeigt die bisherigen Läufe mit Ergebnis. |
| **Bearbeiten** | Öffnet den Dialog **Zeitplan bearbeiten**. Änderungen gelten ab dem nächsten Lauf. |
| **Duplizieren** | Öffnet den Dialog **Zeitplan erstellen** mit allen Werten der Aufgabe als Kopie. Angelegt wird sie erst, wenn Du speicherst. |
| **Deaktivieren** / **Aktivieren** | Pausiert die Aufgabe oder setzt sie fort. |
| **Löschen** | Entfernt die Aufgabe nach Bestätigung im Dialog **Zeitplan löschen**. |

Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket) und nenne die Server-ID und den Namen der Aufgabe.
