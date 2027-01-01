---
slug: "backups-erstellen-und-wiederherstellen"
language: "de"
title: "So erstellst, sperrst und stellst Du Backups Deines Rootservers wieder her"
description: "Backups Deines Rootservers erstellen, vor dem Löschen schützen, wiederherstellen und Backup-Plätze erweitern"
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
short_title: "Backups erstellen"
sort: 7
related: ["rootserver/dashboard/set-up-scheduled-tasks", "rootserver/dashboard/reinstall-operating-system", "rootserver/dashboard/change-resources-and-addons", "rootserver/dashboard/overview-and-power"]
---

Ein **Backup** sichert Deinen kompletten Rootserver: Betriebssystem, Programme, Einstellungen und Daten. Läuft nach einem Update etwas schief oder hast Du versehentlich etwas gelöscht, setzt Du den Server auf den gesicherten Stand zurück. Diese Anleitung zeigt Dir, wie Du Backups erstellst, sperrst, wiederherstellst und löschst.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 1:21](https://www.youtube.com/watch?v=w6-gGOYewME&t=81s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=w6-gGOYewME

> [!NOTE]
> Für Backups brauchst Du im Team das Recht **Backups**. Damit kann ein Mitglied Backups auch wiederherstellen und löschen. Ist Dein Server abgelaufen, ist die Seite nicht erreichbar. Ist er gesperrt, kannst Du keine Backups erstellen.

## Backup erstellen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Rootservers.

2. **Backups öffnen**\
   Klicke in der linken Seitenleiste auf **Backups**.

3. **Dialog öffnen**\
   Klicke auf **Backup erstellen**. Es öffnet sich der Dialog **Backup erstellen**.

   ![Backup-Liste eines Rootservers mit drei Backups, eines davon gesperrt, und markiertem Button „Backup erstellen“](images/01-backup-erstellen.webp)

4. **Backup benennen**\
   Trage unter **Backup-Name** einen Namen ein, an dem Du die Sicherung später wiedererkennst, z.B. „Vor Update“. Ohne Namen lässt sich das Backup nicht starten.

   ![Dialog „Backup erstellen“ mit dem Backup-Namen „Vor Update“ im markierten Feld „Backup-Name“](images/02-backup-benennen.webp)

5. **Backup starten**\
   Klicke auf **Erstellen**. Du erhältst die Meldung „Backup wird erstellt“. Das Backup erscheint in der Liste mit dem Status **In Bearbeitung** und wechselt auf **Fertig**, sobald es abgeschlossen ist. Erst dann siehst Du auch seine Größe.

Dein Server läuft während des Backups weiter. Der Dialog spricht von einem „Snapshot“: Gemeint ist dieselbe Sicherung des ganzen Servers, eine eigene Snapshot-Funktion daneben gibt es nicht.

> [!TIP]
> Erstelle vor größeren Änderungen wie einem Systemupdate, einer Neuinstallation oder dem Wiederherstellen eines älteren Backups immer ein frisches Backup.

### Wartezeit zwischen zwei Backups

Zwischen zwei manuell erstellten Backups musst Du 15 Minuten warten. Versuchst Du es früher, erscheint „Backup Cooldown aktiv“ mit der verbleibenden Wartezeit. Backups aus geplanten Aufgaben sind davon nicht betroffen.

Solange ein Backup läuft, sind andere Aktionen am Server wie Starten, Stoppen, eine Neuinstallation oder Änderungen an der Firewall gesperrt. Dann erscheint „Server nicht verfügbar“. Warte, bis das Backup **Fertig** ist.

## Backup-Plätze

Neben der Überschrift **Backups** siehst Du, wie viele Backups Du noch anlegen kannst. Wie viele Plätze Dein Paket hat, zeigt Dir diese Anzeige.

Sind alle Plätze belegt, zeigt der Dialog **Backup erstellen** den Hinweis „Du hast … von … Backups. Um ein neues Backup zu erstellen, muss ein altes gelöscht werden.“ Du hast dann zwei Möglichkeiten:

- **Ältestes Backup automatisch löschen**\
  Hakst Du diese Option an, wird das älteste nicht gesperrte Backup gelöscht. Das passiert erst, nachdem das neue Backup erfolgreich fertig ist. Sind alle Backups gesperrt, erscheint „Alle Backups sind gesperrt“ und es wird kein neues Backup erstellt.
- **Backup-Plätze erweitern**\
  Über diesen Button oben rechts auf der Seite buchst Du weitere Plätze. Es öffnet sich der Dialog **Ressourcen ändern**, wie unter [Ressourcen ändern und Addons buchen](/tutorials/rootserver/dashboard/change-resources-and-addons) beschrieben. Den Button sehen nur Team-Inhaber und nur, solange Dein Paket noch mehr Plätze anbietet.

![Dialog „Backup erstellen“ bei 5 von 5 belegten Backup-Plätzen mit dem Hinweis, dass ein altes Backup gelöscht werden muss, und markierter Option „Ältestes Backup automatisch löschen“](images/03-backup-plaetze-voll.webp)

## Backups verwalten

Jede Zeile in der Liste hat rechts ein Menü. Darüber stehen Dir folgende Aktionen zur Verfügung:

| Aktion | Beschreibung |
| --- | --- |
| **Wiederherstellen** | Setzt Deinen Server auf den Stand des Backups zurück. Nur bei Backups mit dem Status **Fertig**. |
| **Sperren** | Schützt das Backup vor dem automatischen Löschen und vor versehentlichem Löschen. |
| **Entsperren** | Hebt die Sperre wieder auf. |
| **Löschen** | Entfernt das Backup endgültig. Bei gesperrten Backups nicht verfügbar. |

Über das Suchfeld **Backups durchsuchen...** findest Du ein Backup anhand seines Namens.

## Backup wiederherstellen

1. **Menü öffnen**\
   Klicke in der Zeile des gewünschten Backups auf das Menü und wähle **Wiederherstellen**. Es öffnet sich der Dialog **Backup wiederherstellen** mit dem Namen des Backups.

   ![Backup-Liste mit geöffnetem Menü des Backups „Nach Einrichtung Webserver“ und markiertem Eintrag „Wiederherstellen“](images/04-backup-wiederherstellen.webp)

2. **Warnung lesen**\
   Der Dialog warnt: „Der aktuelle Serverstand wird dabei vollständig überschrieben und kann nicht zurückgeholt werden. Der Server wird während der Wiederherstellung gestoppt.“

3. **Wiederherstellung starten**\
   Klicke auf **Wiederherstellen**, oder auf **Abbrechen**, um nichts zu verändern. Du erhältst die Meldung „Backup wird wiederhergestellt“.

Während der Wiederherstellung wird Dein Server gestoppt, ohne sauber heruntergefahren zu werden. Anschließend wird er mit dem Stand des Backups wieder gestartet. In der Kopfzeile siehst Du währenddessen den Hinweis **Aktion läuft**.

> [!WARNING]
> Alles, was Du nach dem Zeitpunkt des Backups auf dem Server geändert oder gespeichert hast, geht verloren. Willst Du den aktuellen Stand behalten, erstelle vorher ein neues Backup.

## Backup löschen

1. **Menü öffnen**\
   Klicke in der Zeile des Backups auf das Menü und wähle **Löschen**. Ist **Löschen** ausgegraut, ist das Backup gesperrt: Wähle zuerst **Entsperren**.

2. **Löschen bestätigen**\
   Im Dialog **Backup löschen** klickst Du auf **Löschen**. Das Backup verschwindet aus der Liste, sobald es endgültig entfernt ist. Das kann einige Minuten dauern.

> [!IMPORTANT]
> Diese Aktion kann nicht rückgängig gemacht werden. Sperre wichtige Backups über **Sperren**, damit sie weder versehentlich noch automatisch gelöscht werden.

## Automatische Backups

Unter **Geplante Aufgaben** legst Du fest, dass Dein Server regelmäßig automatisch ein Backup erstellt, z.B. jede Nacht. Diese Backups heißen in der Liste „Schedule:“ gefolgt vom Namen der Aufgabe. Wie das geht, erfährst Du unter [Geplante Aufgaben für den Rootserver](/tutorials/rootserver/dashboard/set-up-scheduled-tasks).

Hat die automatische Bereinigung ein Backup gelöscht, um Platz zu schaffen, nennt Dir eine Zeile unter der Liste, welches Backup das war.

## Was ein Backup nicht enthält

> [!NOTE]
> Hast Du einen externen Speicher als zusätzliche Festplatte gebucht, ist er standardmäßig nicht im Backup enthalten. Sichere Daten darauf zusätzlich auf anderem Weg.

Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket) und nenne die Server-ID und den Namen des Backups.
