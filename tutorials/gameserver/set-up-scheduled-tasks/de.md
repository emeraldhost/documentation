---
slug: "geplante-aufgaben-einrichten"
language: "de"
title: "So richtest Du geplante Aufgaben auf Deinem Gameserver ein"
description: "Automatische Backups, Neustarts und Konsolenbefehle auf einem Gameserver planen"
tags: []
date: "2026-10-20"
visibility: "public"
updated: "2026-12-30"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Geplante Aufgaben einrichten"
sort: 10
related: ["gameserver/create-backup", "gameserver/server-overview-and-power", "gameserver/use-console", "general/teams/manage-roles-and-permissions"]
---

Seit EmeraldHost 2.0 kannst Du in der Verwaltung Deines Servers **geplante Aufgaben** anlegen. Damit erledigt Dein Server Dinge automatisch, z.B. regelmäßige Neustarts, Backups oder Konsolenbefehle. Du legst fest, wie oft und um welche Uhrzeit eine Aufgabe läuft, und kannst sie jederzeit pausieren, ändern oder manuell starten.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 2:27](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=147s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

> [!NOTE]
> Pro Server kannst Du bis zu 20 geplante Aufgaben anlegen. Wie viele Du noch anlegen kannst, siehst Du oben auf der Seite **Geplante Aufgaben**.

## Verfügbare Aktionen

| Aktion | Beschreibung | Höchstens alle |
| ------ | ------------ | -------------- |
| **Start** | Startet Deinen Server, wenn er aus ist. | 15 Minuten |
| **Stopp** | Fährt Deinen Server sauber herunter. | 15 Minuten |
| **Neustart** | Fährt Deinen Server sauber herunter und startet ihn neu. | 30 Minuten |
| **Backup** | Erstellt ein Backup Deines Servers. | 60 Minuten |
| **Befehl senden** | Schickt einen Befehl an die Konsole, z.B. eine Nachricht an alle Spieler. | 5 Minuten |
| **Wipe** | Erstellt ein Backup und setzt danach die Welt zurück. Nur bei Spielen, die Wipes unterstützen, z.B. [Rust](/tutorials/gameserver/rust/wipe-server). | 1 Tag |

Die Spalte **Höchstens alle** zeigt den kürzesten Abstand zwischen zwei Läufen derselben Aufgabe. Kürzere Abstände bietet Dir der Assistent nicht an, er zeigt dann z.B. „Neustarts laufen höchstens alle 30 Minuten.“ Wechselst Du die Aktion, passt er den Zeitplan automatisch an und weist Dich darauf hin.

## Benötigte Rechte

Bist Du nicht Inhaber des Teams, brauchst Du in Deiner Rolle das Recht **Geplante Aufgaben**. Zusätzlich brauchst Du für jede Aktion das Recht, das diese Aktion auch von Hand verlangt:

| Aktion | Zusätzliches Recht |
| ------ | ------------------ |
| **Start**, **Stopp**, **Neustart** | **Starten & Stoppen** |
| **Befehl senden** | **Konsole: Befehle senden** |
| **Backup** | **Backups** |
| **Wipe** | **Welten** |

Das gilt für das Anlegen, Bearbeiten, Pausieren, Löschen und manuelle Ausführen einer Aufgabe. Fehlt Dir das Recht für eine Aktion, kannst Du Aufgaben mit dieser Aktion nicht verwalten. Fehlen Dir alle, zeigt der Assistent den Hinweis „Dir fehlen die Rechte für alle Aktionen. Der Inhaber des Teams kann sie Dir freigeben.“ Wie Rollen funktionieren, erfährst Du unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).

## Geplante Aufgabe erstellen

1. **Geplante Aufgaben öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Geplante Aufgaben**.

2. **Zeitplan erstellen**\
   Klicke auf **Zeitplan erstellen**.

3. **Aktion wählen**\
   Wähle unter **Aktion**, was automatisch passieren soll. Der **Name** wird aus Aktion und Zeitplan vorgeschlagen, Du kannst ihn aber ändern.

   Bei **Befehl senden** trägst Du im Feld **Befehl** den Befehl so ein, wie Du ihn in der Konsole eingeben würdest, ohne `/` am Anfang.

   ![Assistent „Zeitplan erstellen“ im Schritt „Aktion“ mit der gewählten Aktion „Neustart“ (1) und der aktiven Option „Nur wenn der Server läuft“ (2)](images/01-zeitplan-aktion-waehlen.webp)

4. **Nur wenn der Server läuft**\
   Ist die Option **Nur wenn der Server läuft** aktiv, wird die Aufgabe übersprungen, solange Dein Server ausgeschaltet ist. Bei der Aktion **Start** gibt es diese Option nicht. Klicke anschließend auf **Weiter**.

5. **Zeitplan festlegen**\
   Lege fest, wann und wie oft die Aufgabe laufen soll. Oben wählst Du die Art des Zeitplans:

   | Auswahl | Wann die Aufgabe läuft |
   | ------- | ---------------------- |
   | **Uhrzeit** | Einmal an jedem gewählten Tag, minutengenau zu der Uhrzeit unter **Um**, z.B. 01:58 |
   | **Minuten** | Alle paar Minuten, z.B. alle 30 Minuten |
   | **Stunden** | Alle paar Stunden, z.B. alle 6 Stunden |
   | **Monatlich** | An einem bestimmten Tag im Monat zur Uhrzeit unter **Um** |

   Außer bei **Monatlich** wählst Du unter **An diesen Tagen** die Wochentage aus (**Täglich**, **Werktags**, **Wochenende** oder einzelne Tage). Klicke anschließend auf **Weiter**.

   > [!NOTE]
   > Alle Uhrzeiten gelten in Deiner Zeitzone, z.B. Europe/Berlin.

   Bei **Minuten** und **Stunden** beschränkst Du die Aufgabe mit **Nur in einem Zeitfenster** auf einen bestimmten Zeitraum. Das Zeitfenster gilt für volle Stunden. Soll eine Aufgabe zu einer genauen Uhrzeit laufen, nimm **Uhrzeit**.

   ![Assistent „Zeitplan erstellen“ im Schritt „Zeitplan“ mit der Auswahl Uhrzeit, Minuten, Stunden und Monatlich, gewählt ist „Uhrzeit“ (1), der Uhrzeit 04:00 unter „Um“ (2) und den Wochentagen unter „An diesen Tagen“ (3)](images/02-zeitplan-festlegen.webp)

6. **Zeitplan speichern**\
   Prüfe in der **Übersicht** die Aktion, den Zeitplan und die nächsten Läufe und klicke auf **Zeitplan speichern**. Die Aufgabe ist sofort nach dem Speichern aktiv.

> [!TIP]
> Unter **Vorlagen** findest Du vorgefertigte Aufgaben, z.B. **Täglicher Neustart um 4 Uhr**, **Tägliches Backup um 3 Uhr** oder **Backup alle 6 Stunden**. Damit legst Du häufige Aufgaben mit wenigen Klicks an.

![Bereich „Vorlagen“ der Seite „Geplante Aufgaben“ mit den Filtern Alle, Backup, Neustart und Befehle und den vorgefertigten Aufgaben; markiert ist die Vorlage „Täglicher Neustart um 4 Uhr“](images/03-vorlagen.webp)

## Automatische Backups

Für Backups gelten ein paar Besonderheiten:

- **Höchstens einmal pro Stunde:** Backups laufen maximal einmal pro Stunde.
- **Backup-Plätze:** Beim Anlegen siehst Du, wie viele Deiner Backup-Plätze bereits belegt sind.
- **Alte Backups automatisch löschen:** Ist diese Option aktiv und sind alle Plätze belegt, wird das älteste nicht gesperrte Backup gelöscht. Gesperrte Backups werden nie gelöscht.

![Assistent „Zeitplan erstellen“ im Schritt „Aktion“ mit der gewählten Aktion „Backup“; markiert sind die Anzeige „Backup-Plätze“ mit 4 von 5 belegt und der aktive Schalter „Alte Backups automatisch löschen“ (1)](images/04-backup-alte-loeschen.webp)

> [!WARNING]
> Ist **Alte Backups automatisch löschen** aus und sind alle Backup-Plätze belegt, wird kein neues Backup erstellt und der Lauf schlägt fehl. Dasselbe passiert, wenn alle vorhandenen Backups gesperrt sind.

> [!TIP]
> Sperre wichtige Backups, damit sie nicht automatisch gelöscht werden. Wie das geht, erfährst Du unter [Backup erstellen](/tutorials/gameserver/create-backup).

Bei einem Test-Server kannst Du keine Backups planen. Die übrigen Aktionen stehen Dir dort zur Verfügung.

## Beispiel: Täglicher Neustart mit Ansagen

So startet Dein Server jede Nacht um 02:00 Uhr neu und Deine Spieler werden vorher im Spiel gewarnt. Du legst für jede Ansage und für den Neustart eine eigene Aufgabe an:

1. **Erste Ansage anlegen**\
   Lege eine Aufgabe mit der Aktion **Befehl senden** an. Trage unter **Befehl** die Nachricht an alle Spieler ein. Welchen Befehl Du dafür brauchst, hängt vom Spiel ab, z.B. `say Der Server startet in 15 Minuten neu` bei Minecraft. Stelle im Schritt **Zeitplan** unter **Uhrzeit** 01:45 ein und speichere den Zeitplan.

2. **Weitere Ansagen duplizieren**\
   Klicke in der Zeile der Ansage auf das Menü (**…**) und dann auf **Duplizieren**. Passe den Text und die Uhrzeit an, z.B. auf 01:55 und 01:58, und speichere.

   ![Assistent „Zeitplan erstellen“ im Schritt „Zeitplan“ für die Ansage: unter „Um“ ist die Uhrzeit 01:58 eingestellt und markiert (1)](images/06-ansage-uhrzeit.webp)

3. **Neustart anlegen**\
   Lege eine Aufgabe mit der Aktion **Neustart** an, die täglich um 02:00 Uhr läuft.

Jede Ansage belegt einen Platz für geplante Aufgaben.

## Aufgaben verwalten

Auf der Seite **Geplante Aufgaben** siehst Du alle angelegten Zeitpläne mit **Häufigkeit**, **Nächste Ausführung** und **Letzte Ausführung**. Jede Zeile hat rechts ein Menü (**…**) mit diesen Einträgen:

| Eintrag | Was passiert |
| ------- | ------------ |
| **Jetzt ausführen** | Führt die Aufgabe sofort einmal aus, unabhängig vom Zeitplan. |
| **Verlauf anzeigen** | Öffnet den **Ausführungsverlauf** mit den bisherigen Läufen und ihrer Ausgabe. Pro Aufgabe bleiben die letzten 50 Läufe gespeichert. |
| **Bearbeiten** | Öffnet den Assistenten erneut, um Aktion oder Zeitplan zu ändern. Änderungen gelten ab dem nächsten Lauf. |
| **Duplizieren** | Öffnet den Assistenten mit allen Werten der Aufgabe als Kopie. Ändere z.B. die Uhrzeit und speichere, erst dann wird die neue Aufgabe angelegt. |
| **Deaktivieren** / **Aktivieren** | Pausiert die Aufgabe oder schaltet sie wieder ein. Eine pausierte Aufgabe zeigt unter **Nächste Ausführung** den Eintrag **Pausiert**. |
| **Löschen** | Entfernt die Aufgabe endgültig. Das lässt sich nicht rückgängig machen. |

![Tabelle der geplanten Aufgaben mit dem geöffneten Menü (…) der Aufgabe „Täglicher Neustart um 4 Uhr“: „Jetzt ausführen“, „Verlauf anzeigen“, „Bearbeiten“, „Duplizieren“ (markiert, 1), „Deaktivieren“ und „Löschen“](images/05-aufgaben-menue.webp)

Im Verlauf kann ein Lauf als **Übersprungen** erscheinen, z.B. wenn **Nur wenn der Server läuft** aktiv war und Dein Server aus war, oder mit dem Hinweis „Ein anderer Zeitplan wird bereits für diesen Server ausgeführt“.

> [!NOTE]
> Ist die Laufzeit Deines Servers abgelaufen, führt Dich die Verwaltung nur noch zur **Übersicht**. Die Seite **Geplante Aufgaben** erreichst Du erst wieder, wenn Du den Server verlängert hast. Mehr dazu unter [Server verlängern](/tutorials/gameserver/renew-server).
