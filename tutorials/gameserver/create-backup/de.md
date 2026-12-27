---
slug: "backup-erstellen"
language: "de"
title: "So erstellst Du ein Backup Deines Gameservers"
description: "Backup auf einem Gameserver erstellen, herunterladen, sperren und wiederherstellen"
tags: []
date: "2026-04-14"
visibility: "public"
updated: "2026-12-28"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Backup erstellen"
sort: 9
related: ["gameserver/set-up-scheduled-tasks", "gameserver/change-resources", "gameserver/use-instances", "gameserver/reinstall-or-update-server"]
---

Mit einem Backup sicherst Du Deinen kompletten Server mit einem Klick: Welt, Konfigurationen und alle weiteren Daten. Frühere Stände kannst Du jederzeit wiederherstellen, Backups herunterladen und wichtige Sicherungen vor versehentlichem Löschen sperren.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 2:51](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=171s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

> [!NOTE]
> Für Backups brauchst Du in Deinem Team das Recht **Backups**. Damit kannst Du Backups erstellen, wiederherstellen und löschen. Bei einem Test-Server stehen Backups nicht zur Verfügung: „Diese Seite steht beim Test-Server nicht zur Verfügung.“

## Backup erstellen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Backups öffnen**\
   Klicke in der linken Seitenleiste auf **Backups**.

3. **Neues Backup anlegen**\
   Klicke auf **Backup erstellen**. Es öffnet sich der Dialog **Backup erstellen**.

   ![Backup-Liste eines Gameservers mit zwei Backups, eines davon gesperrt, und markiertem Button „Backup erstellen“](images/01-backup-erstellen.webp)

4. **Backup benennen**\
   Trage im Feld **Backup-Name** einen Namen ein, an dem Du die Sicherung später wiedererkennst, z.B. „Vor Mod-Update“. Ohne Namen lässt sich das Backup nicht erstellen.

   ![Dialog „Backup erstellen“ mit dem Namen „Vor Mod-Update“ im Feld „Backup-Name“ (1) und markiertem Button „Erstellen“ (2)](images/02-backup-benennen.webp)

5. **Backup starten**\
   Klicke auf **Erstellen**. Du siehst die Meldung „Backup wird erstellt“ mit dem Hinweis, dass der Vorgang einige Minuten dauern kann. In der Tabelle zeigt das Backup währenddessen den Fortschritt an.

6. **Backup prüfen**\
   Ist das Backup fertig, steht es in der Tabelle mit **Name**, **Größe** und dem Zeitpunkt unter **Erstellt**. Unter dem Namen siehst Du zusätzlich die Prüfsumme des Backups.

> [!TIP]
> Erstelle vor größeren Änderungen wie einem Versionswechsel, neuen Mods oder einer Neuinstallation immer ein Backup. So kannst Du jederzeit zum vorherigen Stand zurück.

Direkt nach einem Backup kannst Du nicht sofort das nächste erstellen. Versuchst Du es trotzdem, erscheint die Meldung „Backup Cooldown aktiv“ mit der verbleibenden Wartezeit.

## Backup-Plätze

Oben auf der Seite **Backups** siehst Du, wie viele Backups Du noch anlegen kannst, z.B. „noch 5 von 5 Backups möglich“. Reichen Dir die Plätze nicht aus, kannst Du über **Backup-Plätze erweitern** weitere hinzubuchen. Es öffnet sich der Dialog **Ressourcen ändern**, in dem Du die Anzahl der Backup-Plätze einstellst. Wie das genau geht, erfährst Du unter [Ressourcen ändern](/tutorials/gameserver/change-resources).

Bei vielen Sicherungen hilft Dir das Suchfeld **Backups durchsuchen...**, ein bestimmtes Backup schnell zu finden.

## Wenn alle Plätze belegt sind

Sind alle Backup-Plätze belegt, zeigt der Dialog **Backup erstellen** den Hinweis „Du hast die maximale Anzahl an Backups erreicht“ mit der Anzahl, z.B. (5/5). Du hast dann zwei Möglichkeiten:

- **Ein altes Backup selbst löschen:** Lösche ein Backup, das Du nicht mehr brauchst, und erstelle danach das neue.
- **Automatische Bereinigung nutzen:** Aktiviere im Dialog die Option **Automatische Bereinigung**. Dann wird das älteste nicht gesperrte Backup gelöscht, sobald das neue Backup erfolgreich fertig ist.

![Dialog „Backup erstellen“ bei belegten Plätzen mit dem Hinweis „Du hast die maximale Anzahl an Backups erreicht (5/5)“ und der markierten Option „Automatische Bereinigung“](images/03-alle-plaetze-belegt.webp)

Gesperrte Backups werden bei der automatischen Bereinigung nie gelöscht. Sind alle Backups gesperrt, erscheint die Meldung „Alle Backups sind gesperrt“ und es wird kein neues Backup erstellt.

Wurde zuletzt ein Backup automatisch gelöscht, steht unter der Tabelle ein Hinweis, welches Backup das war, zusammen mit einem Link zu **Geplante Aufgaben**.

> [!CAUTION]
> Die automatische Bereinigung löscht Dein ältestes Backup endgültig. Sperre Sicherungen, die Du auf keinen Fall verlieren möchtest, vorher über **Sperren**.

## Backups verwalten

Jede Zeile in der Tabelle hat rechts ein Menü (**…**). Darüber stehen Dir folgende Aktionen zur Verfügung:

| Aktion | Beschreibung |
|--------|--------------|
| **Herunterladen** | Lädt das Backup auf Deinen PC herunter. |
| **Wiederherstellen** | Setzt Deinen Server auf den Stand des Backups zurück. |
| **Sperren** / **Entsperren** | Schützt ein wichtiges Backup vor dem Löschen oder hebt den Schutz wieder auf. Gesperrte Backups erkennst Du am Schloss-Symbol. |
| **Löschen** | Entfernt das Backup endgültig. Bei gesperrten Backups ist **Löschen** ausgegraut. |

**Herunterladen** und **Wiederherstellen** sind erst verfügbar, wenn das Backup erfolgreich fertig ist. Ist ein Backup fehlgeschlagen, kannst Du es nur noch löschen.

## Backup wiederherstellen

1. **Menü öffnen**\
   Klicke in der Zeile des gewünschten Backups auf das Menü (**…**).

2. **Wiederherstellen wählen**\
   Klicke auf **Wiederherstellen**. Es öffnet sich der Dialog **Backup wiederherstellen**, der Dir noch einmal anzeigt, aus welchem Backup Du Deinen Server wiederherstellst.

   ![Backup-Liste mit geöffnetem Menü des Backups „Wöchentliches Backup“ und markiertem Eintrag „Wiederherstellen“](images/04-backup-wiederherstellen-menue.webp)

3. **Option für bestehende Dateien prüfen**\
   Die Option **Bestehende Dateien vor dem Wiederherstellen löschen** ist standardmäßig aktiviert. Sie entfernt alle vorhandenen Serverdateien, bevor das Backup eingespielt wird, es bleiben also keine alten Dateien zurück.

   ![Dialog „Backup wiederherstellen“ mit der aktivierten Option „Bestehende Dateien vor dem Wiederherstellen löschen“ (1) und dem Button „Wiederherstellen“ (2)](images/05-backup-wiederherstellen-dialog.webp)

4. **Wiederherstellung starten**\
   Klicke auf **Wiederherstellen**, um den Vorgang zu starten, oder auf **Abbrechen**, um nichts zu verändern.

Dein Server wird dabei gestoppt. Während der Wiederherstellung siehst Du die Anzeige „Backup wird wiederhergestellt“ mit den Schritten **Backup herunterladen** und **Dateien wiederherstellen**.

> [!WARNING]
> Der Dialog weist darauf hin: Der aktuelle Serverstand wird dabei vollständig überschrieben und kann nicht zurückgeholt werden. Änderungen, die Du nach dem Backup gemacht hast, gehen verloren. Erstelle bei Bedarf vorher ein neues Backup vom aktuellen Stand.

Erscheint die Meldung „Dein Server war gerade mit einem anderen Vorgang beschäftigt“, wurde nichts wiederhergestellt. Warte, bis der andere Vorgang fertig ist, und versuche es dann erneut.

## Backup löschen

1. **Menü öffnen**\
   Klicke in der Zeile des Backups auf das Menü (**…**) und wähle **Löschen**. Ist das Backup gesperrt, entsperre es vorher über **Entsperren**.

2. **Löschen bestätigen**\
   Im Dialog **Backup löschen** wirst Du gefragt, ob Du das Backup wirklich löschen möchtest. Klicke auf **Löschen**, um es zu entfernen, oder auf **Abbrechen**.

> [!IMPORTANT]
> Diese Aktion kann nicht rückgängig gemacht werden. Sperre wichtige Sicherungen über **Sperren**, damit sie nicht versehentlich gelöscht werden.

## Automatische Backups

Backups musst Du nicht immer von Hand anlegen. Unter **Geplante Aufgaben** kannst Du festlegen, dass Dein Server regelmäßig automatisch ein Backup erstellt, z.B. jede Nacht. Sind dabei alle Backup-Plätze belegt, schlägt ein geplantes Backup fehl, außer Du hast im Zeitplan festgelegt, dass alte Backups automatisch gelöscht werden. Wie das geht, erfährst Du unter [Geplante Aufgaben einrichten](/tutorials/gameserver/set-up-scheduled-tasks).

> [!TIP]
> Ein Instanzwechsel braucht ebenfalls einen freien Backup-Platz. Mehr dazu unter [Instanzen nutzen](/tutorials/gameserver/use-instances).
