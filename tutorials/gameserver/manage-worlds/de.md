---
slug: "welten-und-spielstaende-verwalten"
language: "de"
title: "So verwaltest Du Welten und Spielstände auf Deinem Gameserver"
description: "Welten und Spielstände in der Verwaltung wechseln, anlegen, hochladen, herunterladen, zurücksetzen und löschen"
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
short_title: "Welten verwalten"
sort: 12
related: ["gameserver/create-backup", "gameserver/manage-players", "gameserver/establish-sftp-connection", "gameserver/minecraft/upload-world"]
---

Auf der Seite **Welten** verwaltest Du die Welten Deines Gameservers, ohne Dateien von Hand zu verschieben. Du legst fest, welche Welt der Server lädt, legst neue Welten an, lädst eigene hoch oder sicherst sie auf Deinen PC. Bei Spielen, die von Spielständen sprechen, heißt die Seite **Spielstände**, sie funktioniert genauso.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 2:06](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=126s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

## Für welche Spiele es die Seite gibt

Die Weltenverwaltung richten wir für jedes Spiel einzeln ein, weil jedes Spiel seine Welten anders speichert. Ob es sie für Dein Spiel gibt, siehst Du in der linken Seitenleiste Deiner Serververwaltung: Dort steht dann der Eintrag **Welten** oder **Spielstände**. Fehlt er, gibt es die Weltenverwaltung für Dein Spiel noch nicht oder Dir fehlt das passende Recht.

Auch der Funktionsumfang hängt vom Spiel ab. Manche Spiele haben genau eine Welt pro Server, andere beliebig viele. Manche erzeugen neue Welten mit einem Seed, also einem Startwert, aus dem das Spiel die Landschaft berechnet, andere nicht. Die Seite zeigt Dir immer nur die Aktionen, die Dein Spiel unterstützt.

Für viele Spiele gibt es zusätzlich eigene Anleitungen, z.B. [Welt hochladen bei Minecraft](/tutorials/gameserver/minecraft/upload-world), [Welt herunterladen bei Minecraft](/tutorials/gameserver/minecraft/download-world), [Welt löschen bei Minecraft](/tutorials/gameserver/minecraft/delete-world) oder [Welt zurücksetzen bei Valheim](/tutorials/gameserver/valheim/reset-world). Schau in der Kategorie Deines Spiels nach.

## Voraussetzungen

- Du brauchst im Team das Recht **Welten**. Ohne dieses Recht siehst Du den Eintrag in der Seitenleiste nicht.
- Zum Hochladen brauchst Du zusätzlich das Recht **Datei-Browser**.
- Für die Option **Vorher Backup erstellen** brauchst Du das Recht **Backups** und einen freien Backup-Platz.
- Ist Dein Server abgelaufen, leitet Dich die Verwaltung auf die **Übersicht** zurück. Die Seite ist erst nach der Verlängerung wieder erreichbar.

Wie Du Rechte vergibst, erfährst Du unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).

## Seite öffnen

Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Welten** bzw. **Spielstände**. Unter der Beschreibung steht, welche Welt der Server gerade lädt. Auf dem Handy siehst Du oben außerdem, ob Dein Server online ist und wie viele Welten auf ihm liegen.

![Seite „Welten“ mit den markierten Buttons „Hochladen“ und „Neue Welt“ (1), der Welt „world“ mit dem Status „Aktiv“ (2) und dem Menü (…) der Zeile „Testwelt“ (3)](images/01-weltenliste.webp)

Die Tabelle zeigt jede Welt mit **Name**, **Pfad**, **Status**, **Größe** und **Zuletzt geändert**. In der Spalte **Status** findest Du:

| Status | Bedeutung |
| --- | --- |
| **Aktiv** | Das ist die Standardwelt. Der Server lädt sie beim Start. |
| **Läuft gerade** | Diese Welt hat der Server gerade geladen. |
| **Ab nächstem Start** | Diese Welt wird beim nächsten Start geladen. |
| **Wird beim nächsten Start erzeugt** | Die Welt ist angelegt, das Spiel erzeugt sie beim nächsten Start. |
| **Unvollständig** | Es fehlen Dateien. Du kannst diese Welt nur herunterladen oder löschen. |
| **Altes Format** | Die Welt liegt noch im alten Format. Der Server wandelt sie beim nächsten Start in das neue Format um. |
| **In Arbeit** | Gerade läuft ein Vorgang für diese Welt. |

Jede Zeile hat rechts ein Menü (**…**) mit den Aktionen für diese Welt.

## So arbeitet die Weltenverwaltung

Viele Spiele lesen ihre Welt nur beim Start. Zum Wechseln, Umbenennen, Zurücksetzen, Wiederherstellen und Löschen, bei manchen Spielen auch zum Herunterladen, stoppt die Verwaltung den Server deshalb kurz. Das passiert nie ohne Rückfrage: Die Dialoge zeigen Dir unter **So läuft es ab**, welche Schritte folgen, und die Buttons sagen genau, was passiert, z.B. **Stoppen, wechseln und starten**. Verbundene Spieler werden dabei kurz getrennt.

In den meisten Dialogen findest Du zwei Schalter:

- **Vorher Backup erstellen**\
  Sichert den ganzen Server in einen freien Backup-Platz, bevor etwas geändert wird. Das Backup findest Du danach unter **Backups**.
- **Server danach wieder starten**\
  Startet den Server nach dem Vorgang automatisch. Ist der Schalter aus, bleibt der Server gestoppt, bis Du ihn startest.

Auf einem Server läuft immer nur ein Vorgang gleichzeitig. Den Fortschritt siehst Du direkt in der Zeile der Welt. Solange ein Vorgang läuft, kannst Du den Server nicht starten oder neu starten, stoppen geht weiterhin.

> [!WARNING]
> Ohne Backup lassen sich Löschen, Zurücksetzen und Ersetzen nicht rückgängig machen. Lass **Vorher Backup erstellen** eingeschaltet, wenn Dir die Welt wichtig ist. Sind alle Backup-Plätze belegt, lösche zuerst unter **Backups** ein altes Backup.

## Standardwelt festlegen oder Welt wechseln

Die Standardwelt ist die Welt, die Dein Server beim Start lädt. Im Menü (**…**) einer Welt hast Du zwei Möglichkeiten:

| Aktion | Was passiert |
| --- | --- |
| **Als Standard festlegen** | Die Welt gilt ab dem nächsten Start. Ein laufender Server läuft weiter. Bei manchen Spielen, z.B. Minecraft, steht der Eintrag nur bei gestopptem Server im Menü. |
| **Jetzt wechseln** | Die Verwaltung stoppt den Server, wechselt die Welt und startet ihn wieder. |

1. **Menü öffnen**\
   Klicke in der Zeile der gewünschten Welt auf das Menü (**…**).

2. **Aktion wählen**\
   Wähle **Als Standard festlegen** oder **Jetzt wechseln**. Beim Wechseln öffnet sich ein Dialog, der Dir zeigt, wie viele Spieler gerade verbunden sind.

   ![Geöffnetes Menü (…) der Welt „Testwelt“ auf dem laufenden Server mit dem markierten Eintrag „Jetzt wechseln“ (1)](images/02-menue-jetzt-wechseln.webp)

3. **Bestätigen**\
   Klicke auf **Stoppen, wechseln und starten** oder bei gestopptem Server auf **Wechseln und starten**.

   ![Dialog „Zu Testwelt wechseln“ mit dem Hinweis „2 Spieler sind gerade verbunden und werden getrennt.“, dem markierten Bereich „So läuft es ab“ (1) und dem markierten Button „Stoppen, wechseln und starten“ (2)](images/03-welt-wechseln-bestaetigen.webp)

> [!NOTE]
> Bei manchen Spielen wählst Du die laufende Welt im Spiel selbst aus oder der Server lädt immer die zuletzt gespeicherte Welt. Dann fehlen diese beiden Aktionen, und die Seitenbeschreibung sagt Dir, wie Dein Spiel die Welt auswählt.

## Neue Welt anlegen

1. **Dialog öffnen**\
   Klicke oben auf **Neue Welt** bzw. **Neuer Spielstand**.

2. **Namen eingeben**\
   Trage unter **Name** einen Namen ein. Der Dialog zeigt Dir, welche Zeichen Dein Spiel erlaubt, und prüft direkt, ob der Name frei ist.

   ![Dialog „Neue Welt anlegen“ mit dem Namen „Abenteuer“ (1), dem Seed 123456789 (2) und dem eingeschalteten Schalter „Danach als Standard festlegen“ (3)](images/04-neue-welt.webp)

3. **Seed eintragen (optional)**\
   Unterstützt Dein Spiel einen Seed, kannst Du ihn im Feld **Seed** eintragen. Das Feld ist optional.

4. **Festlegen, wann sie lädt**\
   Mit **Danach als Standard festlegen** und, wo angeboten, **Wann soll sie laden?** bestimmst Du, ob die neue Welt **Beim nächsten Start** oder sofort mit **Jetzt wechseln** geladen wird.

5. **Anlegen**\
   Klicke auf **Welt anlegen** bzw. den Button, der Dir den Ablauf nennt, z.B. **Anlegen und neu starten**.

Das Spiel erzeugt die Welt selbst beim Start. Je nach Spiel kann es also einen Moment dauern, bis sie in der Liste vollständig erscheint.

## Welt hochladen

Eine Welt aus dem Einzelspieler oder von einem anderen Server bringst Du mit **Hochladen** auf Deinen Server.

1. **Upload-Dialog öffnen**\
   Klicke oben auf **Hochladen**. Es öffnet sich der Dialog **Welt hochladen**, der Dir zeigt, welche Datei Dein Spiel erwartet und wo Du sie auf Deinem PC findest.

2. **Datei auswählen**\
   Klicke auf **Datei auswählen** oder ziehe die Datei in das Feld **Datei hierher ziehen**. Unter dem Feld steht, wie groß eine Datei höchstens sein darf.

   ![Dialog „Welt hochladen“ mit dem markierten Feld „Datei hierher ziehen“ samt Button „Datei auswählen“ und dem Upload-Limit „Bis 5 GB pro Datei“](images/05-welt-hochladen.webp)

3. **Hochladen**\
   Klicke auf **Hochladen**. Lass das Fenster offen, bis der Upload fertig ist. Auf dem Server ändert sich bis dahin nichts.

4. **Rückfragen beantworten**\
   Gibt es schon eine Welt mit diesem Namen, wählst Du **Ersetzen** oder **Neuer Name**. Mit **Neuer Name** bleiben beide Welten erhalten. Passt der Aufbau der Datei nicht zu Deinem Spiel, zeigt Dir der Dialog **Struktur passt nicht**, was fehlt.

> [!TIP]
> Ist Deine Welt größer als das Upload-Limit, lade sie per SFTP hoch. Der Upload-Dialog zeigt Dir unter **Größere Welten per SFTP hochladen** den passenden Ordner auf dem Server. Wie Du Dich verbindest, steht unter [SFTP-Verbindung herstellen](/tutorials/gameserver/establish-sftp-connection).

## Welt herunterladen

1. **Download starten**\
   Wähle im Menü (**…**) der Welt **Herunterladen**.

2. **Archiv erstellen**\
   Klicke auf **Archiv erstellen**. Die Verwaltung packt die Welt in ein Archiv im Format `.tar.gz`. Bietet Dein Spiel eigene Sicherungen an, kannst Du sie mit **Sicherungen mitnehmen** in das Archiv packen.

   ![Dialog „Testwelt herunterladen“ mit dem Hinweis zum Archiv im Format .tar.gz, dem Hinweis, auf dem laufenden Server vorher save-all in der Konsole einzugeben, und dem markierten Button „Archiv erstellen“](images/06-archiv-erstellen.webp)

3. **Archiv herunterladen**\
   Sobald **Archiv bereit** erscheint, klicke auf **Herunterladen**. Das Archiv steht Dir danach 30 Minuten lang zur Verfügung, der Dialog zeigt die verbleibende Zeit an.

Läuft Dein Server, stoppt die Verwaltung ihn je nach Spiel für eine vollständige Kopie kurz, oder im Archiv steckt der Stand der letzten Speicherung. Der Dialog sagt Dir, was bei Deinem Spiel passiert, und nennt Dir bei manchen Spielen einen Befehl, mit dem Du vorher in der Konsole speicherst. Manche Spiele lädst Du ohne **Sicherungen mitnehmen** als einzelne Datei herunter, nur mit den Sicherungen entsteht ein Archiv. Unter Windows 11 öffnest Du das Archiv per Doppelklick, sonst z.B. mit 7-Zip.

## Welt umbenennen

1. **Umbenennen wählen**\
   Wähle im Menü (**…**) der Welt **Umbenennen**.

2. **Neuen Namen eingeben**\
   Trage unter **Neuer Name** den neuen Namen ein. Ist es Deine Standardwelt, trägt die Verwaltung den neuen Namen auch in die Einstellungen ein, damit der Server sie weiter lädt.

3. **Bestätigen**\
   Klicke auf **Umbenennen** oder, wenn der Server dafür gestoppt werden muss, auf **Stoppen, umbenennen und starten**.

## Welt zurücksetzen

Mit **Zurücksetzen** löschst Du eine Welt, und das Spiel erzeugt beim nächsten Start eine neue. Das ist praktisch, wenn Du mit Deinen Mitspielern neu anfangen möchtest.

1. **Zurücksetzen wählen**\
   Wähle im Menü (**…**) der Welt **Zurücksetzen**. Es öffnet sich der Dialog **Welt zurücksetzen**.

2. **Umfang wählen (falls angeboten)**\
   Bei manchen Spielen wählst Du unter **Umfang**, wie gründlich zurückgesetzt wird.

   ![Dialog „Welt zurücksetzen“ eines Spiels mit mehreren Stufen: markierte Auswahl „Umfang“ mit „Alles“, „Nur Welt“ und „Nur Spieler“ (1) über den Schaltern „Vorher Backup erstellen“ und „Server danach wieder starten“](images/07-welt-zuruecksetzen.webp)

3. **Bestätigen**\
   Klicke auf **Zurücksetzen** bzw. **Stoppen, zurücksetzen und starten**.

> [!CAUTION]
> Beim Zurücksetzen gehen Bauten, Inventare und der Fortschritt aller Spieler in dieser Welt verloren. Ohne Backup lässt sich das nicht zurückholen. Sag Deinen Spielern am besten vorher Bescheid.

## Wiederherstellungspunkte des Spiels nutzen

Manche Spiele legen beim Speichern automatisch eigene Sicherungen ihrer Welt an. Diese Wiederherstellungspunkte findest Du unter der Tabelle im Bereich **Wiederherstellungspunkte**, auf dem Handy im Menü (**…**) der Welt unter **Sicherung von … zurückholen**.

1. **Stand auswählen**\
   Suche im Bereich **Wiederherstellungspunkte** den Stand aus, zu dem Du zurück möchtest.

2. **Wiederherstellen**\
   Klicke im Menü der Zeile auf **Wiederherstellen**. Bei Spielen mit nur einer Welt heißt die Aktion **Übernehmen**.

   ![Bereich „Wiederherstellungspunkte“ unter der Weltentabelle mit drei automatischen Sicherungen der Welt „Dedicated“ von heute und dem geöffneten Menü der neuesten Sicherung mit markiertem Eintrag „Wiederherstellen“](images/08-wiederherstellungspunkte.webp)

3. **Bestätigen**\
   Der Dialog **Früheren Stand wiederherstellen** zeigt Dir, welcher Stand eingespielt wird. Alles, was seitdem in der Welt passiert ist, geht verloren.

Wiederherstellungspunkte sichern nur die Welt. Den ganzen Server mit Mods und Einstellungen sicherst Du unter **Backups**, siehe [Backup erstellen](/tutorials/gameserver/create-backup).

## Welt löschen

1. **Löschen wählen**\
   Wähle im Menü (**…**) der Welt **Löschen**. Es öffnet sich der Dialog **Welt löschen**, der Dir zeigt, wie viel Speicher frei wird.

2. **Namen eintippen**\
   Tippe zur Bestätigung den Namen der Welt in das Feld.

3. **Endgültig löschen**\
   Klicke auf **Welt löschen** bzw. auf den Button, der Dir den Ablauf nennt, z.B. **Stoppen, löschen und starten**.

Deine Standardwelt und die Welt, die gerade läuft, kannst Du nicht löschen. Der Eintrag ist dann ausgegraut und nennt den Grund. Lege zuerst eine andere Welt als Standard fest oder wechsle zu ihr. Die Sicherungen, die das Spiel für die gelöschte Welt angelegt hat, werden mit gelöscht.

## Spiele mit genau einer Welt

Hat Dein Spiel genau eine Welt pro Server, zeigt die Seite statt einer Tabelle eine Karte mit Deiner Welt, ihrer Größe, dem letzten Speicherzeitpunkt und dem **Speicherort**. Dort findest Du die Buttons **Herunterladen**, **Ersetzen** und **Zurücksetzen**. Mit **Ersetzen** lädst Du eine eigene Welt hoch, die die bisherige ersetzt. Die Schritte sind dieselben wie oben beim Hochladen.

![Karte „Welt“ eines Spiels mit genau einer Welt: Größe, letzter Speicherzeitpunkt, der markierte „Speicherort“ (1) und die markierten Buttons „Herunterladen“, „Ersetzen“ und „Zurücksetzen“ (2)](images/09-eine-welt-karte.webp)

Wer auf Deiner Welt spielt, verwaltest Du unter [Spieler verwalten](/tutorials/gameserver/manage-players). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
