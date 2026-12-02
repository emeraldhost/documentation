---
slug: "motd-aendern"
language: "de"
title: "So änderst Du die MOTD auf Deinem Minecraft Java Edition Server"
description: "Die Servernachricht (MOTD) Deines Minecraft-Servers im Config-Editor ändern, mit Farben, Formatierungen und Vorschau"
tags: []
date: "2023-10-15"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "MOTD ändern"
sort: 23
related: ["gameserver/use-config-editor", "gameserver/minecraft/change-server-icon", "gameserver/minecraft/increase-slots", "gameserver/use-file-browser"]
---

Die **MOTD** (Message of the Day) ist die Servernachricht, die Spieler in ihrer Serverliste unter dem Namen Deines Servers sehen. Im **Config-Editor** änderst Du sie direkt in der Verwaltung, mit Farben, Formatierungen und einer Vorschau, wie Dein Server in der Serverliste aussieht.

> [!NOTE]
> Bist Du nicht Inhaber des Teams, brauchst Du in Deiner Rolle das Recht **Config-Editor**, sonst siehst Du den Eintrag in der Seitenleiste nicht.

## MOTD im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellung finden**\
   Klicke links unter **Einstellungen** auf **Allgemein**. Dort findest Du die Einstellung **Servernachricht (MOTD)**. Sie steht auch im **Einfachen Modus** zur Verfügung.

3. **Text eingeben**\
   Trage Deine Nachricht in die Eingabefelder ein. Du hast zwei Zeilen, jede in einem eigenen Feld. Insgesamt sind höchstens 256 Zeichen erlaubt, Farb- und Formatcodes zählen mit.

4. **Farben und Formatierungen einfügen**\
   Klicke zuerst in die Zeile, die Du gestalten möchtest. Unter **In Zeile 1 einfügen** bzw. **In Zeile 2 einfügen** findest Du 16 Farbfelder und die Buttons **Fett**, **Kursiv**, **Unterstrichen**, **Durchgestrichen** und **Zurücksetzen**. Ein Klick fügt den passenden Code an der Cursorposition ein, z.B. `§c` für Rot. Fährst Du mit der Maus über ein Farbfeld, siehst Du Name und Code der Farbe. **Zurücksetzen** (`§r`) hebt Farbe und Format für den Rest der Zeile auf.

5. **Vorschau prüfen**\
   Neben den Eingabefeldern, auf schmalen Bildschirmen darunter, siehst Du unter **Vorschau in der Serverliste**, wie Dein Server in der Serverliste erscheint: mit Server-Icon, Spieleranzahl und Deiner Nachricht. Den Namen in der ersten Zeile legt jeder Spieler selbst fest, er gehört nicht zur MOTD.

   ![Config-Editor, Feld „Servernachricht (MOTD)“: die beiden Zeilen mit §aWillkommen auf emerald.game und §7Survival mit Freunden samt den Farbfeldern und Formatierungen unter „In Zeile 2 einfügen“ (1) und die „Vorschau in der Serverliste“ (2)](images/01-motd.webp)

6. **Prüfen und speichern**\
   Unten erscheint die Leiste **Ungespeicherte Änderungen**. Klicke auf **Prüfen und speichern**. Ist Dein Server gestoppt, wird die Änderung direkt gespeichert und gilt beim nächsten Start.

7. **Speicherart wählen**\
   Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**. Wähle unter **Beim Speichern**:

   | Option | Was passiert |
   | ------ | ------------ |
   | **Neu starten** | Der Server wird gestoppt, die Änderung wird gespeichert und der Server startet sofort wieder. Das ist die Voreinstellung. |
   | **Gestoppt lassen** | Der Server wird gestoppt und die Änderung wird gespeichert. Er bleibt danach aus, bis Du ihn startest. |

   Klicke anschließend auf **Stoppen, speichern und starten** bzw. **Stoppen und speichern**.

   ![Dialog „Änderungen speichern“ mit der Änderung an „Servernachricht (MOTD)“, unter „Beim Speichern“ ist „Neu starten“ gewählt und „Ohne Neustart“ gesperrt (1), der Button „Stoppen, speichern und starten“ (2)](images/02-aenderungen-speichern.webp)

> [!NOTE]
> Die MOTD steht in der Datei `server.properties`, die Dein Server beim Stoppen überschreibt. Deshalb ist die Option **Ohne Neustart** bei dieser Änderung gesperrt: Der Server muss zum Speichern gestoppt werden. Alle Spieler werden dabei getrennt.

## MOTD direkt in der Datei ändern

Du kannst die MOTD auch direkt in der Datei `server.properties` ändern, z.B. im [Datei-Browser](/tutorials/gameserver/use-file-browser) oder per [SFTP](/tutorials/gameserver/establish-sftp-connection).

1. **Server stoppen**\
   Klicke rechts in der Kopfzeile auf **Stoppen** und bestätige. Warte, bis Dein Server **Offline** ist.

2. **Datei öffnen**\
   Öffne die Datei `server.properties` im obersten Ordner Deines Servers.

3. **Eintrag ändern**\
   Suche die Zeile, die mit `motd=` beginnt, und ändere den Text dahinter:

   ```properties
   motd=Willkommen auf unserem Server!
   ```

   ![Dialog „Datei bearbeiten“ mit der Datei server.properties, die Zeile motd=Willkommen auf unserem Server! (1) und der Button „Speichern“ (2) sind markiert](images/03-server-properties-motd.webp)

4. **Speichern und starten**\
   Speichere die Datei und klicke in der Kopfzeile auf **Starten**.

> [!WARNING]
> Bearbeite `server.properties` nur, während Dein Server gestoppt ist. Änderst Du die Datei bei laufendem Server, überschreibt er sie beim Stoppen und Deine Änderung geht verloren.

> [!TIP]
> Farben, Formatierungen und die zweite Zeile richtest Du am einfachsten im Config-Editor ein, dort siehst Du das Ergebnis sofort in der Vorschau. Mehr zu allen Einstellungen findest Du in [Config-Editor nutzen](/tutorials/gameserver/use-config-editor). Wenn etwas nicht klappt, öffne im Dashboard ein Support-Ticket.
