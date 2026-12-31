---
slug: "server-wipen"
language: "de"
title: "So wipst Du Deinen Rust Server und stellst den Wipe-Countdown ein"
description: "Rust Server von Hand oder automatisch wipen, Blueprints behalten oder löschen, eine neue Karte erzeugen und den Wipe-Countdown im Spiel richtig einstellen"
tags: []
date: "2026-12-31"
visibility: "public"
cta: "gameserver"
product_keys: ["rust"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server wipen"
sort: 15
related: ["gameserver/rust/change-seed", "gameserver/rust/change-world-size", "gameserver/rust/create-backup", "gameserver/manage-worlds"]
---

Bei einem Wipe fängt Dein Rust Server von vorne an: Karte, Bauten und Spielstände werden gelöscht, und der Server erzeugt beim nächsten Start alles neu. Du startest ihn von Hand auf der Seite **Welten** oder planst ihn unter **Geplante Aufgaben**, dann wipt sich Dein Server automatisch.

> [!IMPORTANT]
> Der Wipe-Countdown im Spiel löscht nichts. Er zeigt nur einen Termin an und steuert die Events vor dem Wipe. Den Wipe selbst startest oder planst Du immer in der Verwaltung.

## Was gelöscht wird

Beim Wipe wählst Du zwischen zwei Stufen:

| Stufe | Weg | Bleibt |
| ----- | --- | ------ |
| **Map-Wipe** | Karte, Bauten, Kisten und Spielerpositionen | gelernte Blueprints, Einstellungen, Plugins |
| **Map- und Blueprint-Wipe** | wie beim Map-Wipe, dazu alle gelernten Blueprints | Einstellungen, Plugins |

> [!NOTE]
> Daten von Plugins im Ordner `oxide/data` oder, mit Carbon, `carbon/data`, z.B. Kits oder Teleport-Punkte, bleiben bei beiden Stufen erhalten. Sollen sie auch zurückgesetzt werden, lösche die passenden Dateien im **Datei-Browser**, während der Server gestoppt ist.

## Server wipen

1. **Welten öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Welten**.

2. **Zurücksetzen wählen**\
   Klicke in der Karte Deiner Welt auf **Zurücksetzen**. Es öffnet sich der Dialog **Welt zurücksetzen**.

   ![Seite „Welten“ eines Rust Servers mit der Karte „Welt“ (Speicherort „rust“): der Button „Zurücksetzen“ neben „Herunterladen“ ist markiert](images/01-welt-zuruecksetzen.webp)

3. **Umfang wählen**\
   Wähle unter **Umfang** entweder **Map-Wipe** oder **Map- und Blueprint-Wipe**.

4. **Backup erstellen**\
   Lass **Vorher Backup erstellen** eingeschaltet. Dafür brauchst Du einen freien Backup-Platz und im Team das Recht **Backups**. Ohne Backup lässt sich der alte Stand nicht zurückholen.

5. **Bestätigen**\
   Klicke auf **Stoppen, zurücksetzen und starten**. Dein Server stoppt, wird gewipt und startet wieder. Das Erzeugen einer neuen Karte kann einige Minuten dauern.

   ![Dialog „Welt zurücksetzen“: unter „Umfang“ ist „Map-Wipe“ gewählt (1), „Vorher Backup erstellen“ ist eingeschaltet (2), darunter der Button „Stoppen, zurücksetzen und starten“ (3)](images/02-umfang-waehlen.webp)

> [!WARNING]
> Ein normaler Neustart wipt Deinen Server nicht. Hast Du aber **Seed**, **Größe der Welt** oder **Karte** geändert, lädt Rust beim nächsten Start eine andere Karte, auf der die bisherigen Bauten fehlen. Ändere diese Werte deshalb nur zusammen mit einem Wipe.

## Eine andere Karte erzeugen

Gleicher **Seed** und gleiche **Größe der Welt** ergeben dieselbe Karte. Möchtest Du nach dem Wipe auf einer neuen Karte spielen, trägst Du vorher einen neuen Seed ein:

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **Seed ändern**\
   Öffne den **Config-Editor** und trage im Bereich **Welt und Karte** eine neue Zahl im Feld **Seed** ein. Speichere die Einstellung.

   ![Config-Editor, Suche „Seed“ im Bereich „Welt und Karte“: im Feld „Seed“ steht die Zahl 1337420, das Feld ist markiert](images/03-seed-aendern.webp)

3. **Server wipen**\
   Führe den Wipe wie oben beschrieben durch. Weil Dein Server gestoppt ist, heißt der Button hier **Zurücksetzen**.

4. **Server starten**\
   Starte Deinen Server. Rust erzeugt dabei die neue Karte.

Möchtest Du die nächsten Karten im Voraus festlegen, nutze **Meine Karten** beim [geplanten Wipe](#wipe-automatisch-planen).

Mehr dazu findest Du unter [Seed ändern](/tutorials/gameserver/rust/change-seed) und [Größe der Welt ändern](/tutorials/gameserver/rust/change-world-size).

## Wipe zum monatlichen Update

Am ersten Donnerstag im Monat erscheint das große Rust-Update, in der Regel gegen 20:00 Uhr deutscher Zeit. Rust setzt dabei in der Regel auch die Karte zurück. So gehst Du an diesem Tag vor:

1. **Spieler informieren**\
   Sag Deinen Spielern vorher Bescheid, wann Du wipst.

2. **Update abwarten**\
   Warte, bis das Update veröffentlicht ist. Das kann sich um eine oder zwei Stunden verschieben.

3. **Server wipen**\
   Führe den Wipe durch. Ist **Automatische Updates** im **Config-Editor** eingeschaltet, lädt Dein Server beim Start auch gleich die neue Version.

Möchtest Du an diesem Tag nicht selbst dabei sein, plane den Wipe, wie im nächsten Abschnitt beschrieben.

## Wipe automatisch planen

1. **Geplante Aufgaben öffnen**\
   Öffne die Verwaltung Deines Servers, klicke in der linken Seitenleiste auf **Geplante Aufgaben** und dann auf **Zeitplan erstellen**.

2. **Wipe wählen**\
   Wähle unter **Aktion** den **Wipe** und unter **Was wird gelöscht?** entweder **Map-Wipe** oder **Map- und Blueprint-Wipe**.

   ![Assistent „Zeitplan erstellen“ im Schritt „Aktion“: „Wipe“ ist gewählt (1), unter „Was wird gelöscht?“ der „Map-Wipe“ (2)](images/04-wipe-planen.webp)

3. **Karte wählen**\
   Lege unter **Karte nach dem Wipe** fest, welche Karte danach kommt:

   | Auswahl | Karte nach dem Wipe |
   | ------- | ------------------- |
   | **Gleiche Karte** | bleibt, wie sie im **Config-Editor** steht |
   | **Zufällige Karte** | jedes Mal ein neuer Seed, die Größe bleibt gleich |
   | **Meine Karten** | die nächste Karte aus Deiner eigenen Liste |

   Bei **Meine Karten** trägst Du für jede Karte **Seed** und **Größe** ein, bis zu 20 Karten sind möglich. Oben steht die Karte für den nächsten Wipe, mit den Pfeilen änderst Du die Reihenfolge. Nach der letzten Karte geht es wieder von vorne los.

   ![Assistent „Zeitplan erstellen“ im Schritt „Aktion“: unter „Karte nach dem Wipe“ ist „Meine Karten“ gewählt (1), darunter stehen zwei Karten mit Seed und Größe (2)](images/05-karte-waehlen.webp)

4. **Backup-Plätze beachten**\
   Vor jedem Wipe entsteht ein Backup, das einen Backup-Platz belegt. Sind alle Plätze belegt, wird nichts gelöscht und der Wipe fällt aus. Mit **Alte Backups automatisch löschen** macht das älteste nicht gesperrte Backup Platz, sobald das neue fertig ist. Klicke anschließend auf **Weiter**.

   ![Assistent „Zeitplan erstellen“ im Schritt „Aktion“, ganz unten: 2 von 5 Backup-Plätzen sind belegt, der Schalter „Alte Backups automatisch löschen“ ist markiert](images/06-backup-plaetze.webp)

5. **Termin festlegen**\
   Wähle Uhrzeit, Wochentag und **Rhythmus** und klicke auf **Weiter**. Was die drei Rhythmen bedeuten, zeigt die Tabelle unten.

   ![Assistent „Zeitplan erstellen“ im Schritt „Zeitplan“: 21:00 Uhr (1), Donnerstag (2) und der Rhythmus „Erste Woche im Monat“ (3) sind eingestellt](images/07-rhythmus.webp)

6. **Prüfen und speichern**\
   Prüfe in der **Übersicht** ganz unten **Die nächsten Läufe**. Bei **Meine Karten** steht dort auch, welche Karte wann kommt. Klicke dann auf **Zeitplan speichern**.

   ![Assistent „Zeitplan erstellen“ in der Übersicht: unten sind die nächsten Termine des Wipes markiert, jeweils der erste Donnerstag im Monat um 21:00 Uhr mit der Karte, die danach kommt](images/08-naechste-termine.webp)

| Rhythmus | Donnerstags läuft der Wipe | Passender Server-Tag |
| -------- | -------------------------- | -------------------- |
| **Jede Woche** | jeden Donnerstag | `weekly` |
| **Alle zwei Wochen** | am ersten, dritten und fünften Donnerstag im Monat | `biweekly` |
| **Erste Woche im Monat** | am ersten Donnerstag im Monat | `monthly` |

Für den Wipe zum monatlichen Update passen Donnerstag, 21:00 Uhr und **Erste Woche im Monat**. Kommt das Update einmal später, läuft der Wipe trotzdem zur geplanten Zeit. Plane ihn dann lieber etwas später.

> [!NOTE]
> Klappt das Backup nicht, bleibt Dein Spielstand unverändert und Du bekommst eine Benachrichtigung. Halte deshalb etwas Abstand zu anderen geplanten Backups. War Dein Server aus, bleibt er nach dem Wipe aus.

Im Team brauchst Du dafür die Rechte **Geplante Aufgaben** und **Welten**. Mehr zu Zeitplänen findest Du unter [Geplante Aufgaben einrichten](/tutorials/gameserver/set-up-scheduled-tasks).

## Wipe-Countdown einstellen

Rust zeigt im Raketensilo einen Countdown bis zum nächsten Wipe. Etwa 24 Stunden vor dem Termin löst er auch Events aus, z.B. den Überflug einer F-15. Den Termin berechnet Rust aus dem Wipe-Tag Deines Servers:

| Tag | Nächster Termin |
| --- | --------------- |
| `weekly` | jeden Donnerstag |
| `biweekly` | am ersten und dritten Donnerstag im Monat, bei drei Wochen Abstand kommt ein weiterer Donnerstag dazu |
| `monthly` | am ersten Donnerstag im Monat |

Ohne weitere Einstellungen gilt 19:00 Uhr Londoner Zeit, also 20:00 Uhr deutscher Zeit.

1. **Config-Editor öffnen**\
   Öffne in der Verwaltung den **Config-Editor**.

2. **Tag eintragen**\
   Trage im Bereich **Allgemein** im Feld **Server-Tags** den Tag ein, der zu Deinem Wipe-Rhythmus passt. Nutze nur einen der drei Tags. Insgesamt sind bis zu vier Tags möglich, z.B. `monthly`, `vanilla` und `EU`.

   ![Config-Editor, Suche „Server-Tags“ im Bereich „Allgemein“: im Feld „Server-Tags“ stehen „monthly“, „vanilla“ und „EU“, das Feld ist markiert](images/09-server-tags.webp)

3. **Speichern und neu starten**\
   Speichere die Einstellung und starte Deinen Server neu.

4. **Termin prüfen**\
   Gib in der **Konsole** `PrintWipe` ein. Rust zeigt Dir dann, wie der Countdown eingestellt ist.

> [!TIP]
> Siehst Du Events vor dem Wipe, obwohl Du gar keinen planst, passt meist der Tag nicht zu Deinem Rhythmus. Dein Spielstand ist dadurch nicht in Gefahr. Möchtest Du die Events ganz abschalten, trage `eventschedulewipeoffset.event_hours_before_wipe 0` in die `server.cfg` ein.

### Einen eigenen Termin festlegen

Wipst Du an einem anderen Tag, legst Du den Termin mit einem UNIX-Zeitstempel fest. Öffne dafür im **Config-Editor** den **Expertenmodus**, wähle links unter **Dateien** die `server.cfg` und füge eine Zeile hinzu. Gibt es die Datei noch nicht, speichere zuerst die **Server-Tags**, dabei wird sie angelegt.

```text title="server.cfg"
wipetimer.wipeUnixTimestampOverride 1799348400
```

Der Zeitstempel im Beispiel steht für den 7. Januar 2027 um 20:00 Uhr deutscher Zeit. Er hat Vorrang vor dem Tag. Liegt er in der Vergangenheit, ignoriert Rust ihn und richtet sich wieder nach dem Tag.

Soll der Countdown regelmäßig an einem anderen Wochentag oder zu einer anderen Uhrzeit enden, nutzt Du diese Zeilen zusammen mit dem Tag:

```text title="server.cfg"
wipetimer.wipeDayofWeek 5
wipetimer.wipeHourofDay 18
wipetimer.wipeTimezone "Europe/Berlin"
```

Das Beispiel stellt den Countdown auf Freitag um 18:00 Uhr deutscher Zeit. `4` steht für Donnerstag, `5` für Freitag.

Speichere die Datei danach und starte Deinen Server neu.

Alle Einstellungen des Countdowns erklärt das [Rust Wiki](https://wiki.facepunch.com/rust/server-wipe-timer). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
