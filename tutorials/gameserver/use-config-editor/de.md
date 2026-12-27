---
slug: "config-editor-nutzen"
language: "de"
title: "So nutzt Du den Config-Editor für Deinen Gameserver"
description: "Servereinstellungen im Config-Editor ändern, mit einfachem Modus, Expertenmodus, Suche und Rohdateien"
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
short_title: "Config-Editor nutzen"
sort: 7
related: ["gameserver/create-backup", "gameserver/server-overview-and-power", "gameserver/use-file-browser", "gameserver/minecraft/change-version"]
---

Mit dem **Config-Editor** änderst Du die Einstellungen Deines Servers direkt in der Verwaltung, ohne Konfigurationsdateien per SFTP herunterladen und bearbeiten zu müssen. Jede Einstellung wird mit einer kurzen Erklärung, ihrem Standardwert und dem erlaubten Wertebereich angezeigt.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 1:43](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=103s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

> [!NOTE]
> In dieser Anleitung dient ein Minecraft-Server als Beispiel. Welche Kategorien, Einstellungen und Dateien Du im Config-Editor siehst, hängt vom Spiel und von der Server-Software ab. Den Config-Editor gibt es nur für Spiele, für die wir ihn eingerichtet haben.

## Config-Editor öffnen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Config-Editor wählen**\
   Klicke in der linken Seitenleiste auf **Config-Editor**.

Bist Du nicht Inhaber des Teams, brauchst Du in Deiner Rolle das Recht **Config-Editor**, sonst siehst Du den Eintrag nicht. Um Dateien im Rohformat zu bearbeiten, brauchst Du zusätzlich das Recht **Datei-Browser**. Die **Java-Version** änderst Du nur mit dem Recht **Version ändern**.

## Einfacher Modus und Expertenmodus

Im Config-Editor wechselst Du über einen Schalter zwischen zwei Ansichten:

| Modus | Inhalt |
| ----- | ------ |
| **Einfacher Modus** | Die wichtigsten Einstellungen Deines Servers, jeweils mit kurzer Erklärung. |
| **Expertenmodus** | Alle Einstellungen, die Startvariablen und die Konfigurationsdateien im Rohformat. Neben jedem Namen steht der Schlüssel aus der Datei. Einige Startvariablen sind je nach Spiel nur lesbar. |

![Kopf des Config-Editors mit dem markierten Schalter zwischen „Einfacher Modus“ und „Expertenmodus“](images/01-einfacher-modus-expertenmodus.webp)

Im **Einfachen Modus** weist Dich ein Hinweis darauf hin, dass der Expertenmodus weitere Einstellungen, Startvariablen und Rohdateien enthält. Über **Zum Expertenmodus** wechselst Du direkt dorthin.

> [!TIP]
> Für die meisten Änderungen reicht der **Einfache Modus**. Den **Expertenmodus** brauchst Du nur, wenn Du eine Einstellung dort nicht findest oder eine Datei im Rohformat bearbeiten möchtest.

## Kategorien

Links unter **Einstellungen** sind die Einstellungen in Kategorien sortiert. Bei einem Minecraft-Server sind das z.B.:

- **Allgemein**
- **Server-Icon**
- **Welt**
- **Gameplay**
- **Spieler und Zugang**
- **Netzwerk und Leistung**
- **Server-Software** (nur im Expertenmodus)
- **Java-Version**
- **Weitere Einstellungen**

Bei anderen Spielen siehst Du andere Kategorien.

## Spieler und Rechte

Bei manchen Spielen findest Du links zusätzlich den Eintrag **Spieler und Rechte**. Dort pflegst Du Spielerlisten wie eine Adminliste oder Bannliste und, je nach Spiel, Rechtegruppen. Werden die Listen auf der Spielerseite gepflegt, heißt der Eintrag **Spieler verwalten** und führt Dich über **Zur Spielerseite** dorthin. Mehr dazu in [Spieler verwalten](/tutorials/gameserver/manage-players).

## Einstellungen finden

Über das Suchfeld oben findest Du eine Einstellung schnell. Im **Einfachen Modus** suchst Du nach dem angezeigten Namen, z.B. „Sichtweite“. Im **Expertenmodus** heißt das Feld **Name oder Schlüssel suchen**. Dort findest Du Einstellungen auch über den Schlüssel, unter dem sie in der Konfigurationsdatei stehen, z.B. `view-distance`.

Zu jeder Einstellung zeigt Dir der Config-Editor:

- **Bezeichnung:** der Name der Einstellung, z.B. **Servernachricht (MOTD)** oder **Maximale Spieler**.
- **Schlüssel:** ein Badge mit dem Namen aus der Datei, z.B. `motd`, `max-players`, `online-mode` oder `hide-online-players`.
- **Beschreibung:** eine kurze Erklärung, was die Einstellung bewirkt.
- **Standard:** der Standardwert, angezeigt als **Standard:**, und, falls vorhanden, der erlaubte Wertebereich.

![Config-Editor im Expertenmodus mit „view-distance“ im Feld „Name oder Schlüssel suchen“ (1) und der Einstellung „Sichtweite“ mit dem Schlüssel-Badge view-distance, der Beschreibung und dem Standardwert samt Wertebereich (2)](images/02-einstellung-suchen.webp)

Einige Einstellungen tragen zusätzlich ein Badge:

| Badge | Bedeutung |
| ----- | --------- |
| **Nur lesbar** | Wird beim Start vom Panel gesetzt und lässt sich hier nicht ändern. Bei Minecraft ist das z.B. der **Spiel-Port** (`server-port`). |
| **Startvariable** | Wird als Startvariable an Deinen Server übergeben. |
| **Neue Welt nötig** | Die Änderung wirkt erst in einer neu erstellten Welt. |
| **Setzt Fortschritt zurück** | Die Änderung setzt Spielstände oder Fortschritt zurück. |
| **Spielregel** | Bei Minecraft eine Spielregel der Welt, die wir nach dem Start über `/gamerule` setzen. |

> [!TIP]
> Bei Minecraft bearbeitest Du die MOTD mit einem eigenen Editor: Du hast zwei Zeilen, Buttons für Farben und Formatierungen (**Fett**, **Kursiv**, **Unterstrichen**, **Durchgestrichen**, **Zurücksetzen**) und siehst unter **Vorschau in der Serverliste** sofort, wie Dein Server in der Serverliste aussieht.

## Rohdateien im Expertenmodus

Im **Expertenmodus** findest Du links zusätzlich die Liste **Dateien**. Bei einem Minecraft-Server sind das z.B.:

- `server.properties`
- `paper-global.yml`
- `paper-world-defaults.yml`
- `spigot.yml`
- `bukkit.yml`

![Linke Spalte des Config-Editors im Expertenmodus mit den Kategorien unter „Einstellungen“ (1) und der Liste „Dateien“ mit server.properties, paper-global.yml, paper-world-defaults.yml, spigot.yml und bukkit.yml (2)](images/03-kategorien-und-dateien.webp)

Dateien, die auf Deinem Server noch nicht existieren, sind mit **Noch nicht angelegt** gekennzeichnet. Viele Dateien legt Dein Spiel erst beim ersten Start an. Der Config-Editor zeigt Dir dann den Hinweis, dass es die Datei noch nicht gibt, und den Button **Server starten**. Sobald die Datei angelegt ist, lädt er die Einstellungen automatisch.

Änderungen an einer Rohdatei speicherst Du zusammen mit den übrigen Einstellungen über **Prüfen und speichern**. Enthält eine Datei einen Syntaxfehler, zeigt der Config-Editor die betroffene Zeile an und sperrt die Einstellungen dieser Datei, bis sie wieder fehlerfrei ist.

## Änderungen speichern

Dein Server liest seine Einstellungen nur beim Start. Deshalb fragt Dich der Config-Editor beim Speichern, wie er mit dem laufenden Server umgehen soll.

1. **Einstellungen ändern**\
   Passe die gewünschten Werte an. Unten erscheint die Leiste **Ungespeicherte Änderungen**. Mit **Verwerfen** machst Du alle Änderungen rückgängig.

2. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern** mit allen geänderten Werten, jeweils alt und neu.

3. **Speicherart wählen**\
   Wähle unter **Beim Speichern**, was passieren soll:

   | Option | Was passiert |
   | ------ | ------------ |
   | **Neu starten** | Der Server wird gestoppt, die Änderungen werden gespeichert und der Server startet sofort wieder. Das ist die Voreinstellung. |
   | **Gestoppt lassen** | Der Server wird gestoppt und die Änderungen werden gespeichert. Er bleibt danach aus, bis Du ihn startest. |
   | **Ohne Neustart** | Der Server läuft weiter. Die Änderungen wirken erst nach dem nächsten Neustart, den Du selbst auslöst. |

4. **Bestätigen**\
   Klicke je nach Auswahl auf **Stoppen, speichern und starten**, **Stoppen und speichern** oder **Speichern**. In der Leiste siehst Du den Fortschritt, z.B. **Server wird gestoppt**, **Änderungen werden gespeichert** und **Server wird gestartet**.

   ![Dialog „Änderungen speichern“ mit der geänderten Einstellung „Maximale Spieler“ von 20 auf 30 (1), den Optionen unter „Beim Speichern“ (2) und dem Button „Stoppen, speichern und starten“ (3)](images/04-aenderungen-speichern.webp)

Ist Dein Server bereits gestoppt, entfällt der Dialog: Die Änderungen werden direkt gespeichert und gelten beim nächsten Start.

> [!NOTE]
> **Ohne Neustart** ist nicht möglich, wenn Du eine Datei geändert hast, die Dein Spiel beim Stoppen selbst überschreibt. Der Dialog weist Dich dann darauf hin. Hast Du **Ohne Neustart** gewählt, erinnert Dich der Hinweis **Neustart nötig** daran, dass die Änderungen erst nach dem nächsten Neustart wirken.

> [!WARNING]
> Fehlerhafte Werte können den Serverstart verhindern. Ändere nur Einstellungen, deren Bedeutung Du kennst, und erstelle vor größeren Änderungen ein [Backup](/tutorials/gameserver/create-backup).

Während der Config-Editor speichert, kannst Du Deinen Server nicht starten oder neu starten. Stoppen bleibt möglich.

## Java-Version ändern

Bei Minecraft findest Du unter **Java-Version** eine Auswahl, mit welcher Java-Version Dein Server startet. Die passende Version ist mit **empfohlen** markiert. Wähle die Version aus und klicke auf **Speichern**. Starte Deinen Server danach neu, damit er mit der neuen Java-Version läuft.

![Karte „Java-Version“ im Config-Editor mit der gewählten Version Java 21 samt Badge „empfohlen“ und dem Button „Speichern“ (1)](images/05-java-version.webp)

## Server startet nach einer Änderung nicht mehr

Startet Dein Server nach einer Änderung nicht mehr, sieh in der **Konsole** nach, welche Fehlermeldung angezeigt wird. Setze die zuletzt geänderte Einstellung anschließend im Config-Editor auf den angezeigten **Standard**-Wert zurück und starte Deinen Server erneut. Hilfe zu häufigen Startfehlern findest Du unter [Fehlermeldungen beim Serverstart verstehen](/tutorials/gameserver/understand-startup-errors).
