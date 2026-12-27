---
slug: "backups-erstellen-und-wiederherstellen"
language: "de"
title: "So erstellst Du Backups Deines TeamSpeak-Servers und stellst sie wieder her"
description: "Backups Deines TeamSpeak-Servers mit Channels, Rechten und Servergruppen erstellen, wiederherstellen, löschen und automatisch anlegen lassen"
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
short_title: "Backups erstellen"
sort: 5
related: ["teamspeak/reinstall-server", "teamspeak/overview-and-settings", "general/billing/upgrade-or-downgrade", "teamspeak/set-up-scheduled-tasks"]
---

Ein **Backup** sichert den aktuellen Stand Deines TeamSpeak-Servers als sogenannten Snapshot, also als Momentaufnahme mit Channels, Rechten und Servergruppen. Geht bei einer Änderung etwas schief, setzt Du Deinen Server mit wenigen Klicks auf diesen Stand zurück. Backups kannst Du von Hand anlegen oder automatisch nach Zeitplan erstellen lassen.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 1:46](https://www.youtube.com/watch?v=HBYagU8C3Xk&t=106s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=HBYagU8C3Xk

## Voraussetzungen

- In Deinem Team hast Du das Recht **Backups**.
- Für automatische Backups brauchst Du zusätzlich das Recht **Geplante Aufgaben**.

## Backup erstellen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines TeamSpeak-Servers.

2. **Backups öffnen**\
   Klicke in der linken Seitenleiste auf **Backups**.

   ![Seitenleiste des TeamSpeak-Servers mit der Gruppe „Verwaltung“ und markiertem Eintrag „Backups“ (1)](images/02-backups-oeffnen.webp)

3. **Neues Backup anlegen**\
   Klicke auf **Backup erstellen**. Es öffnet sich der Dialog **Backup erstellen**.

   ![Backup-Liste mit zwei Backups und markierter Schaltfläche „Backup erstellen“ (1)](images/03-backup-erstellen.webp)

4. **Backup benennen**\
   Trag im Feld **Backup-Name** einen Namen ein, an dem Du die Sicherung später wiedererkennst, z.B. „Vor Umbau der Channels“.

   ![Dialog „Backup erstellen“ mit dem Backup-Namen „Vor Umbau der Channels“ (1) und markierter Schaltfläche „Erstellen“ (2)](images/04-backup-benennen.webp)

5. **Backup starten**\
   Klicke auf **Erstellen**. Das Backup erscheint danach in der Tabelle mit **Name**, **Größe** und dem Zeitpunkt unter **Erstellt**.

> [!TIP]
> Erstelle vor größeren Änderungen an Channels, Gruppen oder Rechten und vor jeder Neuinstallation ein Backup. So kannst Du jederzeit zum vorherigen Stand zurück.

## Backup-Plätze

Wie viele Backups Du anlegen kannst, hängt von Deinem Paket ab. Oben auf der Seite **Backups** siehst Du, wie viele Plätze noch frei sind, z.B. „noch 3 von 5 Backups möglich“. Reichen Dir die Plätze nicht aus, klicke auf **Backup-Plätze erweitern**. Es öffnet sich der Dialog **Ressourcen ändern**, in dem Du weitere Backup-Plätze dazubuchst. Den Preis siehst Du dort, bevor Du bestätigst. Die Schaltfläche siehst Du nur, wenn Du Ressourcen ändern darfst (das ist dem Team-Inhaber vorbehalten) und Dein Paket noch mehr Backup-Plätze anbietet. Mehr dazu unter [Upgrade oder Downgrade](/tutorials/general/billing/upgrade-or-downgrade).

![Kopf der Seite „Backups“ mit markiertem Hinweis „noch 3 von 5 Backups möglich“ (1), daneben die Platzanzeige, und der Schaltfläche „Backup-Plätze erweitern“ (2)](images/05-backup-plaetze.webp)

### Wenn alle Plätze belegt sind

Sind alle Plätze belegt, zeigt der Dialog **Backup erstellen** einen Hinweis wie „Du hast 5 von 5 Backups. Um ein neues Backup zu erstellen, muss ein altes gelöscht werden.“ Du hast dann zwei Möglichkeiten:

- **Ältestes Backup automatisch löschen**\
  Setze den Haken bei dieser Option. Sobald das neue Backup fertig ist, wird Dein ältestes Backup gelöscht. Schlägt das neue Backup fehl, bleibt das alte erhalten.
- **Platz von Hand schaffen**\
  Lösche zuerst ein Backup, das Du nicht mehr brauchst, oder buche als Team-Inhaber über **Backup-Plätze erweitern** weitere Plätze dazu, sofern Dein Paket das anbietet.

![Dialog „Backup erstellen“ bei vollen Plätzen mit dem Hinweis „Du hast 5 von 5 Backups“ und markierter Option „Ältestes Backup automatisch löschen“ (1)](images/06-alle-plaetze-belegt.webp)

Ohne Haken und ohne freien Platz wird kein neues Backup erstellt.

> [!WARNING]
> Backups Deines TeamSpeak-Servers lassen sich nicht sperren. Mit der Option **Ältestes Backup automatisch löschen** wird immer das älteste Backup gelöscht, auch wenn es Dir wichtig ist. Prüfe vorher, welches das ist.

## Backup wiederherstellen

1. **Menü öffnen**\
   Klicke in der Zeile des gewünschten Backups rechts auf das Menü (**…**).

2. **Wiederherstellen wählen**\
   Klicke auf **Wiederherstellen**. Es öffnet sich der Dialog **Backup wiederherstellen**, der Dir noch einmal anzeigt, aus welchem Backup Du Deinen Server wiederherstellst.

   ![Backup-Liste mit geöffnetem Menü des Backups „Vor Umbau der Channels“ und markiertem Eintrag „Wiederherstellen“ (1)](images/07-backup-wiederherstellen.webp)

3. **Wiederherstellung starten**\
   Klicke auf **Wiederherstellen**, um den Vorgang zu starten, oder auf **Abbrechen**, um nichts zu verändern.

> [!CAUTION]
> Der Dialog weist darauf hin: Der aktuelle Serverstand wird dabei vollständig überschrieben und kann nicht zurückgeholt werden. Alles, was Du nach dem Backup geändert hast, geht verloren. Erstelle bei Bedarf vorher ein neues Backup vom aktuellen Stand.

Die Anzahl der Slots, die Du aktuell gebucht hast, bleibt nach der Wiederherstellung erhalten, auch wenn das Backup aus einer Zeit mit mehr oder weniger Slots stammt.

## Backup löschen

1. **Menü öffnen**\
   Klicke in der Zeile des Backups rechts auf das Menü (**…**) und wähle **Löschen**.

2. **Löschen bestätigen**\
   Im Dialog **Backup löschen** wirst Du gefragt, ob Du das Backup wirklich löschen möchtest. Klicke auf **Löschen**, um es zu entfernen, oder auf **Abbrechen**.

> [!IMPORTANT]
> Das Backup wird endgültig gelöscht. Diese Aktion kann nicht rückgängig gemacht werden.

## Automatische Backups

Unter **Geplante Aufgaben** lässt Du Deinen Server regelmäßig automatisch ein Backup erstellen, z.B. jede Nacht.

1. **Geplante Aufgaben öffnen**\
   Klicke in der linken Seitenleiste auf **Geplante Aufgaben**.

2. **Zeitplan erstellen**\
   Klicke auf **Zeitplan erstellen**.

3. **Aktion Backup wählen**\
   Wähle unter **Aktion** den Eintrag **Backup**. Unter **Backup-Plätze** siehst Du, wie viele Plätze schon belegt sind.

   ![Assistent „Zeitplan erstellen“ mit der Aktion „Backup“, markierter Anzeige „Backup-Plätze“ (1) und eingeschalteter Option „Alte Backups automatisch löschen“ (2)](images/08-automatische-backups.webp)

4. **Alte Backups automatisch löschen**\
   Die Option **Alte Backups automatisch löschen** ist bei einem neuen Backup-Zeitplan bereits eingeschaltet. Sind alle Plätze belegt, wird dann das älteste Backup gelöscht. Klicke anschließend auf **Weiter**.

5. **Zeitplan festlegen und speichern**\
   Lege fest, wann und wie oft das Backup laufen soll, klicke auf **Weiter** und prüfe in der **Übersicht** Deine Angaben. Klicke auf **Zeitplan speichern**.

Automatische Backups erscheinen in der Liste mit dem Namen `Schedule: <Name des Zeitplans>`. Hat die automatische Bereinigung ein altes Backup gelöscht, siehst Du unter der Tabelle einen Hinweis wie „Damit Platz für neue Backups war, wurde vor 2 Stunden … gelöscht.“

> [!WARNING]
> Schaltest Du **Alte Backups automatisch löschen** aus, wird bei vollen Plätzen kein neues Backup erstellt und der Lauf schlägt fehl.

Neben Backups kannst Du unter **Geplante Aufgaben** auch das Starten, Stoppen und Neustarten Deines Servers planen. Wie das geht, erfährst Du unter [Geplante Aufgaben einrichten](/tutorials/teamspeak/set-up-scheduled-tasks).

## Backups und Neuinstallation

Deine Backups speichern wir getrennt von Deinem TeamSpeak-Server. Sie bleiben deshalb auch bei einer Neuinstallation erhalten, und Du kannst danach einen früheren Stand wiederherstellen. Mehr dazu unter [TeamSpeak-Server neu installieren](/tutorials/teamspeak/reinstall-server).

> [!TIP]
> Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
