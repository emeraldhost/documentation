---
slug: "geplante-aufgaben-einrichten"
language: "de"
title: "So richtest Du geplante Aufgaben für Deinen TeamSpeak-Server ein"
description: "Start, Stopp, Neustart und Backups Deines TeamSpeak-Servers zeitgesteuert planen und bestehende Zeitpläne verwalten"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
cta: "teamspeak"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Geplante Aufgaben einrichten"
sort: 6
related: ["teamspeak/create-and-restore-backups", "teamspeak/overview-and-settings", "gameserver/set-up-scheduled-tasks", "general/teams/manage-roles-and-permissions"]
---

Unter **Geplante Aufgaben** lässt Du Deinen TeamSpeak-Server Dinge automatisch erledigen, z.B. jede Nacht neu starten oder regelmäßig ein Backup anlegen. Du legst fest, wie oft und um welche Uhrzeit eine Aufgabe läuft, und kannst sie jederzeit pausieren, ändern oder von Hand starten.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 1:23](https://www.youtube.com/watch?v=HBYagU8C3Xk&t=83s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=HBYagU8C3Xk

## Voraussetzungen

- In Deinem Team hast Du das Recht **Geplante Aufgaben**. Ohne dieses Recht ist der Eintrag in der Seitenleiste ausgegraut.
- Für jede Aktion brauchst Du zusätzlich das Recht, das sie auch von Hand verlangt, siehe [Benötigte Rechte](#benoetigte-rechte).

## Verfügbare Aktionen

| Aktion | Beschreibung | Höchstens alle |
| ------ | ------------ | -------------- |
| **Start** | Startet den Server, wenn er aus ist. | 15 Minuten |
| **Stopp** | Fährt den Server sauber herunter. | 15 Minuten |
| **Neustart** | Fährt den Server sauber herunter und startet ihn neu. | 30 Minuten |
| **Backup** | Erstellt ein Backup des Servers. | 60 Minuten |

Die Spalte **Höchstens alle** zeigt den kürzesten Abstand zwischen zwei Läufen derselben Aufgabe. Kürzere Abstände bietet Dir der Assistent nicht an und weist Dich z.B. mit „Neustarts laufen höchstens alle 30 Minuten.“ darauf hin. Konsolenbefehle wie bei einem Gameserver gibt es für TeamSpeak nicht.

<a name="benoetigte-rechte"></a>

## Benötigte Rechte

Bist Du nicht Inhaber des Teams, brauchst Du neben **Geplante Aufgaben** für jede Aktion ein weiteres Recht:

| Aktion | Zusätzliches Recht |
| ------ | ------------------ |
| **Start**, **Stopp**, **Neustart** | **Starten & Stoppen** |
| **Backup** | **Backups** |

Das gilt für das Anlegen, Bearbeiten, Pausieren, Löschen und manuelle Ausführen einer Aufgabe. Aktionen, für die Dir das Recht fehlt, bietet Dir der Assistent nicht an. Fehlen Dir alle, zeigt er den Hinweis „Dir fehlen die Rechte für alle Aktionen. Der Inhaber des Teams kann sie Dir freigeben.“ Wie Rollen funktionieren, erfährst Du unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).

## Geplante Aufgabe erstellen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines TeamSpeak-Servers.

2. **Geplante Aufgaben öffnen**\
   Klicke in der linken Seitenleiste auf **Geplante Aufgaben**. Neben dem Seitentitel siehst Du, wie viele Aufgaben Du noch anlegen kannst, z.B. „noch 18 von 20 Aufgaben möglich“.

3. **Zeitplan erstellen**\
   Klicke auf **Zeitplan erstellen**. Es öffnet sich der Assistent **Zeitplan erstellen** mit den Schritten **Aktion**, **Zeitplan** und **Übersicht**.

   ![Liste der geplanten Aufgaben mit zwei Zeitplänen, dem Suchfeld und markierter Schaltfläche „Zeitplan erstellen“ (1)](images/03-zeitplan-erstellen.webp)

4. **Aktion wählen**\
   Wähle unter **Aktion**, was automatisch passieren soll. Der **Name** wird aus Aktion und Zeitplan vorgeschlagen, Du kannst ihn aber ändern.

   ![Assistent „Zeitplan erstellen“ im Schritt „Aktion“ mit markierter Auswahl unter „Aktion“ (1) und der Option „Nur wenn der Server läuft“ (2)](images/04-aktion-waehlen.webp)

5. **Nur wenn der Server läuft**\
   Ist die Option **Nur wenn der Server läuft** aktiv, wird der Lauf übersprungen, solange Dein Server aus ist. Bei der Aktion **Start** gibt es diese Option nicht. Klicke anschließend auf **Weiter**.

6. **Zeitplan festlegen**\
   Wähle oben zwischen **Uhrzeit**, **Minuten**, **Stunden** und **Monatlich**. Bei **Uhrzeit** läuft die Aufgabe minutengenau zu der Zeit, die Du unter **Um** einstellst. Bei **Minuten** und **Stunden** gibst Du an, alle wie viele Minuten oder Stunden sie läuft. Du legst außer bei **Monatlich** auch fest, an welchen Tagen sie läuft (**Täglich**, **Werktags**, **Wochenende** oder einzelne Wochentage). Bei **Minuten** und **Stunden** beschränkst Du die Aufgabe mit **Nur in einem Zeitfenster** auf einen Zeitraum in vollen Stunden mit **Von** und **Bis**. Klicke anschließend auf **Weiter**.

   > [!NOTE]
   > Alle Uhrzeiten gelten in Deiner Zeitzone. Welche das ist, zeigt Dir der Assistent an.

   ![Assistent „Zeitplan erstellen“ im Schritt „Zeitplan“ mit markierter Auswahl zwischen Uhrzeit, Minuten, Stunden und Monatlich (1) und der Schaltfläche „Weiter“ (2)](images/06-zeitplan-festlegen.webp)

7. **Zeitplan speichern**\
   Prüfe in der **Übersicht** Aktion, Zeitplan und **Die nächsten Läufe**. Über **Ändern** springst Du zurück zum passenden Schritt. Klicke auf **Zeitplan speichern**. Die Aufgabe ist sofort nach dem Speichern aktiv.

   ![Assistent „Zeitplan erstellen“ im Schritt „Übersicht“ mit Aktion, Zeitplan und den nächsten Läufen und markierter Schaltfläche „Zeitplan speichern“ (1)](images/07-zeitplan-speichern.webp)

Gibt es für Deinen Server **Vorlagen**, findest Du sie unterhalb der Liste. Ein Klick auf eine Vorlage öffnet den Assistenten direkt in der **Übersicht**, mit allen Werten bereits ausgefüllt.

![Bereich „Vorlagen“ unter der Liste der geplanten Aufgaben mit dem Filter Alle, Backup und Neustart und vier Vorlagen, z.B. „Tägliches Backup um 3 Uhr“](images/08-vorlagen.webp)

## Automatische Backups

Wählst Du die Aktion **Backup**, siehst Du unter **Backup-Plätze**, wie viele Plätze bereits belegt sind. Die Option **Alte Backups automatisch löschen** ist bei einem neuen Backup-Zeitplan bereits eingeschaltet: Sind alle Plätze belegt, wird dann das älteste Backup gelöscht.

![Assistent „Zeitplan erstellen“ mit der Aktion „Backup“, markierter Anzeige „Backup-Plätze“ (1) und eingeschalteter Option „Alte Backups automatisch löschen“ (2)](images/09-automatische-backups.webp)

> [!WARNING]
> Backups Deines TeamSpeak-Servers lassen sich nicht sperren. Mit **Alte Backups automatisch löschen** wird immer das älteste Backup ersetzt. Schaltest Du die Option aus und sind alle Plätze belegt, wird kein neues Backup erstellt und der Lauf schlägt fehl.

Automatische Backups erscheinen unter **Backups** mit dem Namen `Schedule: <Name des Zeitplans>`. Wie Du Backups wiederherstellst und weitere Plätze buchst, erfährst Du unter [Backups erstellen und wiederherstellen](/tutorials/teamspeak/create-and-restore-backups).

## Beispiel: Nächtlicher Neustart mit Backup

1. **Backup anlegen**\
   Lege eine Aufgabe mit der Aktion **Backup** an, die täglich um 03:00 Uhr läuft.

2. **Neustart anlegen**\
   Lege eine zweite Aufgabe mit der Aktion **Neustart** an, die täglich um 04:00 Uhr läuft.

So sicherst Du jede Nacht den aktuellen Stand, bevor Dein Server neu startet.

## Aufgaben verwalten

Auf der Seite **Geplante Aufgaben** siehst Du alle Zeitpläne mit **Häufigkeit**, **Nächste Ausführung**, Status und **Letzte Ausführung**. Über das Suchfeld **Zeitpläne durchsuchen...** findest Du einen Zeitplan über seinen Namen. Jede Zeile hat rechts ein Menü (**…**) mit diesen Einträgen:

| Eintrag | Was passiert |
| ------- | ------------ |
| **Jetzt ausführen** | Führt die Aufgabe sofort einmal aus, unabhängig vom Zeitplan. Du bekommst die Meldung „Zeitplan-Ausführung gestartet“. |
| **Verlauf anzeigen** | Öffnet den **Ausführungsverlauf** mit den bisherigen Läufen und ihrer Ausgabe. |
| **Bearbeiten** | Öffnet den Assistenten **Zeitplan bearbeiten** in der **Übersicht**. Änderungen gelten ab dem nächsten Lauf, bisherige Läufe bleiben im Verlauf. |
| **Duplizieren** | Öffnet den Assistenten **Zeitplan erstellen** mit allen Werten der Aufgabe als Kopie. Angelegt wird sie erst, wenn Du speicherst. |
| **Deaktivieren** / **Aktivieren** | Pausiert die Aufgabe oder schaltet sie wieder ein. Eine pausierte Aufgabe zeigt unter **Nächste Ausführung** den Eintrag **Pausiert**. |
| **Löschen** | Öffnet den Dialog **Zeitplan löschen**. Mit **Zeitplan löschen** entfernst Du die Aufgabe endgültig, das lässt sich nicht rückgängig machen. |

![Liste der geplanten Aufgaben mit den Spalten Häufigkeit, Nächste Ausführung, Status und Letzte Ausführung, geöffnetem Menü des Backup-Zeitplans (täglich um 03:00 Uhr) und markiertem Eintrag „Jetzt ausführen“ (1)](images/10-aufgaben-verwalten.webp)

Den **Verlauf anzeigen** kannst Du immer öffnen. Die übrigen Einträge siehst Du nur, wenn Du das Recht für die Aktion der Aufgabe hast. Im Verlauf kann ein Lauf als **Übersprungen** erscheinen, z.B. wenn **Nur wenn der Server läuft** aktiv war und Dein Server aus war, oder wenn zur selben Zeit schon ein anderer Zeitplan für diesen Server lief.

## Wenn alle Plätze belegt sind

Sind alle Plätze für Aufgaben belegt, zeigt die Seite neben dem Titel z.B. „alle 20 Aufgaben-Slots belegt“, und die Vorlagen sind gesperrt. Lösche dann eine Aufgabe, die Du nicht mehr brauchst. Bietet Dein Paket weitere Plätze an und darfst Du Ressourcen ändern, siehst Du statt **Zeitplan erstellen** die Schaltfläche **Mehr Plätze buchen**. Weitere Plätze kosten extra, was Du zahlst, siehst Du im Dialog **Ressourcen ändern**, bevor Du bestätigst.

> [!TIP]
> Ist die Laufzeit Deines Servers abgelaufen, führt Dich die Seite **Geplante Aufgaben** zur **Übersicht** zurück, bis Du den Server verlängert hast. Ist Dein Server gesperrt, siehst Du Deine Aufgaben und ihren Verlauf weiterhin, kannst sie aber nicht anlegen, ändern oder ausführen. Mehr dazu unter [TeamSpeak-Server im Dashboard verwalten](/tutorials/teamspeak/overview-and-settings). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
