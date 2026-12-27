---
slug: "datei-browser-nutzen"
language: "de"
title: "So nutzt Du den Datei-Browser Deines Gameservers"
description: "Dateien und Ordner Deines Gameservers direkt im Dashboard anlegen, hochladen, bearbeiten und verwalten"
tags: []
date: "2026-10-20"
visibility: "public"
updated: "2026-12-28"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Datei-Browser nutzen"
sort: 5
related: ["gameserver/establish-sftp-connection", "gameserver/use-config-editor", "gameserver/create-backup", "gameserver/use-instances"]
---

Mit dem **Datei-Browser** verwaltest Du die Dateien Deines Servers direkt im Dashboard, ganz ohne zusätzliches Programm. Du kannst Dateien und Ordner anlegen, hochladen, bearbeiten, kopieren, verschieben, umbenennen, packen, entpacken und löschen.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 1:13](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=73s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

> [!NOTE]
> Für den Datei-Browser brauchst Du in Deinem Team das Recht **Datei-Browser**. Mit diesem Recht kannst Du alle Dateien Deines Servers ansehen, hochladen, bearbeiten und löschen, auch alle Einstellungsdateien. Mehr dazu unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).

## Datei-Browser öffnen

Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Datei-Browser**. Ordner klappst Du mit einem Klick auf. Die Pfadleiste über der Liste zeigt Dir, in welchem Ordner Du Dich gerade befindest. Mit dem Haus-Symbol am Anfang der Pfadleiste springst Du zurück in den obersten Ordner Deines Servers.

## SFTP-Zugangsdaten

Ganz oben im **Datei-Browser** findest Du vier Karten mit Deinen SFTP-Zugangsdaten: **FTP Server**, **FTP Port**, **FTP Benutzername** und **FTP Passwort**. SFTP ist ein verschlüsselter Weg, mit einem Programm wie FileZilla auf Deine Serverdateien zuzugreifen. Auf dem Smartphone sind die Karten hinter **FTP-Zugangsdaten** zusammengeklappt.

Über das Augen-Symbol zeigst Du das Passwort an. Mit einem Klick auf einen Wert kopierst Du ihn. Wie Du Dich mit diesen Daten verbindest und ein neues Passwort erzeugst, erfährst Du unter [SFTP-Verbindung herstellen](/tutorials/gameserver/establish-sftp-connection).

> [!WARNING]
> Das SFTP-Passwort gilt für alle Gameserver in Deinem Team. Erzeugst Du über **FTP-Passwort neu generieren** ein neues Passwort, ist das bisherige für alle Gameserver im Team sofort ungültig.

## Dateien und Ordner anlegen

1. **Ordner wählen**\
   Navigiere im **Datei-Browser** in den Ordner, in dem Du etwas anlegen möchtest.

2. **Datei oder Ordner anlegen**\
   Klicke oben auf **Neue Datei** oder **Neuer Ordner**. Alternativ öffnest Du das Menü (**⋮**) eines Ordners und wählst dort **Neue Datei** oder **Neuer Ordner**.

   ![Datei-Browser eines Minecraft-Servers mit den Buttons „Neue Datei“, „Neuer Ordner“ und „Dateien hochladen“ (1) und der Pfadleiste mit dem Haus-Symbol (2) über der Dateiliste](images/01-datei-browser-werkzeugleiste.webp)

3. **Namen eintragen**\
   Gib bei einer Datei den Namen mit Dateiendung ein, z.B. `config.json`. Für Ordnernamen verwendest Du am besten nur Buchstaben, Zahlen, Bindestriche und Unterstriche.

## Dateien hochladen

1. **Zielordner öffnen**\
   Navigiere im **Datei-Browser** in den Ordner, in den die Dateien sollen.

2. **Dateien hochladen**\
   Klicke auf **Dateien hochladen** und wähle die Dateien auf Deinem Computer aus. Du kannst Dateien auch direkt aus Deinem Dateimanager auf die Liste ziehen. Dann erscheint der Hinweis „Dateien hier ablegen“ mit dem Zielordner.

3. **Fortschritt prüfen**\
   Oben in der Kopfzeile siehst Du, wie viele Uploads laufen und wie weit sie sind. Mit einem Klick darauf öffnest Du das Fenster **Upload-Fortschritt** mit den Details.

Über das Menü (**⋮**) eines Ordners und **In Ordner hochladen** lädst Du Dateien direkt in diesen Ordner, ohne ihn vorher zu öffnen.

> [!IMPORTANT]
> Für einzelne Dateien gibt es ein Upload-Limit. Ist eine Datei größer, wird sie nicht hochgeladen und Du siehst die Meldung „Datei größer als das Upload-Limit von …“ mit dem genauen Limit. Solche Dateien lädst Du per [SFTP-Verbindung](/tutorials/gameserver/establish-sftp-connection) hoch.

> [!TIP]
> Auch für viele Dateien auf einmal, z.B. eine komplette Welt oder ein Modpack, ist eine SFTP-Verbindung meist zuverlässiger und schneller.

## Dateien bearbeiten

1. **Datei öffnen**\
   Klicke doppelt auf eine Textdatei oder wähle im Menü (**⋮**) der Datei **Bearbeiten**. Es öffnet sich der Dialog **Datei bearbeiten** mit einem Code-Editor.

2. **Änderungen speichern**\
   Klicke auf **Speichern** oder drücke `Ctrl+S`.

   ![Dialog „Datei bearbeiten“ mit der geöffneten server.properties im Code-Editor und markiertem Button „Speichern“](images/02-datei-bearbeiten.webp)

Dateien, die sich nicht im Editor öffnen lassen, z.B. Archive oder Bilder, lädt ein Doppelklick herunter.

> [!TIP]
> Viele Einstellungen Deines Servers kannst Du bequemer über den [Config-Editor](/tutorials/gameserver/use-config-editor) ändern, statt die Konfigurationsdateien von Hand zu bearbeiten.

## Navigation und Suche

- **Suche:** Über **Dateien durchsuchen** findest Du Dateien und Ordner schnell. Durchsucht werden nur bereits geladene Ordner. Klappe weitere Ordner auf, um mehr Dateien zu finden.
- **Sortieren:** Klicke auf die Spalte **Name**, **Größe** oder **Zuletzt geändert**, um die Liste danach zu sortieren. Ein zweiter Klick kehrt die Reihenfolge um. Auf dem Smartphone ist die Spalte **Zuletzt geändert** ausgeblendet.
- **Alle auswählen:** Mit **Alle auswählen** markierst Du alle Einträge im aktuellen Ordner. Daneben siehst Du, wie viele Ordner und Dateien darin liegen, z.B. „9 Ordner • 12 Dateien“. In einem Unterordner heißt die Option „Alles in … auswählen“ mit dem Pfad des Ordners.
- **Änderungen per SFTP:** Hast Du Dateien per SFTP geändert, lade die Seite neu, damit der Datei-Browser die Änderungen anzeigt.

## Aktionen im Datei-Menü

Über das Menü (**⋮**) am Ende einer Zeile erreichst Du folgende Aktionen. Das Menü öffnet sich auch mit einem Rechtsklick auf die Zeile.

| Aktion | Beschreibung |
| ------ | ------------ |
| **Bearbeiten** | Öffnet eine Textdatei im Editor. |
| **Herunterladen** | Lädt die Datei auf Deinen Computer herunter. |
| **Kopieren** | Legt eine Kopie der Datei an. |
| **Verschieben** | Verschiebt die Datei oder den Ordner an einen Zielpfad, den Du eingibst. |
| **Umbenennen** | Gibt der Datei oder dem Ordner einen neuen Namen. Tastenkürzel: `F2`. |
| **Pfad kopieren** | Kopiert den Pfad in die Zwischenablage. |
| **Berechtigungen** | Ändert die Zugriffsrechte der Datei oder des Ordners. |
| **Komprimieren** | Packt die Datei in ein Archiv. |
| **Entpacken** | Entpackt ein Archiv, z.B. eine `.zip`- oder `.tar.gz`-Datei, in den Ordner, in dem es liegt. |
| **Löschen** | Löscht die Datei oder den Ordner. Tastenkürzel: `Entf`. |

Bei Ordnern findest Du im Menü zusätzlich **In Ordner hochladen**, **Neue Datei** und **Neuer Ordner**. **Bearbeiten**, **Herunterladen**, **Kopieren** und **Komprimieren** gibt es nur bei Dateien, **Entpacken** nur bei Archiven.

![Geöffnetes Menü (⋮) der Datei server.properties mit den markierten Aktionen von „Bearbeiten“ bis „Löschen“](images/03-datei-menue.webp)

> [!WARNING]
> Beim **Entpacken** können Dateien mit gleichem Namen im Zielordner überschrieben werden. Gelöschte Dateien kannst Du nicht wiederherstellen: „Diese Aktion kann nicht rückgängig gemacht werden.“ Erstelle vor dem Löschen oder vor größeren Änderungen am besten ein [Backup](/tutorials/gameserver/create-backup).

## Berechtigungen ändern

Berechtigungen legen fest, wer eine Datei lesen, schreiben oder ausführen darf. Normalerweise musst Du sie nicht ändern. Manche Programme oder Startskripte brauchen aber z.B. das Recht zum Ausführen.

1. **Dialog öffnen**\
   Öffne das Menü (**⋮**) der Datei oder des Ordners und wähle **Berechtigungen**. Es öffnet sich der Dialog **Berechtigungen ändern**.

2. **Wert eintragen**\
   Trage im Feld **Berechtigungen** einen dreistelligen Wert ein, z.B. `644` für normale Dateien oder `755` für Ordner und ausführbare Dateien.

3. **Übernehmen**\
   Klicke auf **Ändern**.

## Mehrere Elemente gleichzeitig bearbeiten

1. **Elemente markieren**\
   Setze das Häkchen vor den Dateien und Ordnern, die Du bearbeiten möchtest. Mit gedrückter `Shift`-Taste markierst Du mehrere Einträge auf einmal.

2. **Aktion wählen**\
   Unten auf der Seite erscheint eine Leiste mit der Anzahl der markierten Elemente. Dort stehen Dir diese Aktionen zur Verfügung:

   - **Herunterladen:** erscheint, sobald Du mindestens eine Datei markiert hast, und lädt alle markierten Dateien einzeln herunter. Ordner werden dabei übersprungen.
   - **Verschieben:** verschiebt alle markierten Elemente an einen Zielpfad, den Du im Dialog **Elemente verschieben** eingibst.
   - **Archivieren:** packt alle markierten Elemente in ein gemeinsames Archiv.
   - **Löschen:** löscht alle markierten Elemente nach einer Bestätigung.

   ![Datei-Browser mit drei markierten Ordnern world, world_nether und world_the_end (1) und der Leiste unten mit „3 Elemente ausgewählt“ und den Aktionen „Verschieben“, „Archivieren“, „Löschen“ und „Abbrechen“ (2)](images/04-mehrere-markieren.webp)

3. **Auswahl aufheben**\
   Mit **Abbrechen** oder der Taste `Esc` hebst Du die Auswahl wieder auf.

> [!TIP]
> Einen ganzen Ordner lädst Du herunter, indem Du ihn markierst, auf **Archivieren** klickst und anschließend das entstandene Archiv herunterlädst.

## Wenn der Server nicht erreichbar ist

Zeigt der Datei-Browser „Server nicht erreichbar“, besteht gerade keine Verbindung zu Deinem Server. Deine Dateien sind sicher und werden wieder angezeigt, sobald die Verbindung steht. Versuche es nach einem Moment mit **Erneut versuchen**. Bleibt das Problem bestehen, [erstelle ein Support-Ticket](/tutorials/general/create-support-ticket).
