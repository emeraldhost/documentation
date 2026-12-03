---
slug: "schwierigkeitsgrad-aendern"
language: "de"
title: "So änderst Du den Schwierigkeitsgrad auf einem Minecraft Java Edition Server"
description: "Schwierigkeitsgrad auf einem Minecraft Java Edition Server im Config-Editor oder in der server.properties ändern"
tags: []
date: "2026-02-04"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Schwierigkeitsgrad ändern"
sort: 25
related: ["gameserver/use-config-editor", "gameserver/minecraft/change-spawn-protection", "gameserver/minecraft/change-simulation-distance", "gameserver/minecraft/change-view-distance"]
---

Der Schwierigkeitsgrad legt fest, wie stark Monster sind und ob Hunger Schaden macht. Du änderst ihn am schnellsten im **Config-Editor** Deiner Serververwaltung, ohne die Datei `server.properties` selbst zu öffnen.

## Die Schwierigkeitsgrade

| Auswahl im Config-Editor | Wert in der `server.properties` | Auswirkung |
| --- | --- | --- |
| **Friedlich** | `peaceful` | Feindliche Monster spawnen nicht, Hunger macht keinen Schaden |
| **Einfach** | `easy` | Monster machen wenig Schaden, Hunger senkt die Gesundheit nicht unter 5 Herzen |
| **Normal** | `normal` | Monster machen mehr Schaden, Hunger senkt die Gesundheit bis auf ein halbes Herz |
| **Schwer** | `hard` | Monster machen den meisten Schaden, Hunger kann tödlich sein |

Ab Werk steht der Schwierigkeitsgrad auf **Einfach** (`easy`).

> [!NOTE]
> Wurde Deine Welt mit aktiver Einstellung **Hardcore** (unter **Gameplay**) erstellt, spielt sie immer auf **Schwer**, egal welchen Schwierigkeitsgrad Du wählst.

## Schwierigkeitsgrad im Config-Editor ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Einstellung suchen**\
   Klicke links unter **Einstellungen** auf **Gameplay** oder suche im Suchfeld nach `Schwierigkeit`. Die Einstellung **Schwierigkeit** siehst Du in beiden Ansichten, **Einfacher Modus** und **Expertenmodus**. Im **Expertenmodus** findest Du sie auch über den Schlüssel `difficulty`.

3. **Schwierigkeitsgrad wählen**\
   Wähle bei **Schwierigkeit** einen der Werte **Friedlich**, **Einfach**, **Normal** oder **Schwer**. Unten erscheint die Leiste **Ungespeicherte Änderungen**.

   ![Config-Editor, Suche „Schwierigkeit“, Karte „Gameplay“: die Einstellung „Schwierigkeit“ mit dem gewählten Wert „Normal“ ist markiert](images/01-schwierigkeit.webp)

4. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Ist Dein Server gestoppt, wird die Änderung direkt gespeichert und gilt beim nächsten Start.

5. **Speicherart wählen**\
   Läuft Dein Server oder startet bzw. stoppt er gerade, öffnet sich der Dialog **Änderungen speichern**. Wähle unter **Beim Speichern**, was mit dem Server passiert:

   | Option | Was passiert |
   | --- | --- |
   | **Neu starten** | Der Server wird gestoppt, die Änderung gespeichert und der Server sofort wieder gestartet. Diese Option ist vorausgewählt. |
   | **Gestoppt lassen** | Der Server wird gestoppt und die Änderung gespeichert. Er bleibt aus, bis Du ihn startest. |
   | **Ohne Neustart** | Steht hier nicht zur Verfügung, weil der Server die `server.properties` beim Stoppen überschreibt. |

6. **Bestätigen**\
   Klicke auf **Stoppen, speichern und starten** oder **Stoppen und speichern**. Der Config-Editor zeigt Dir den Fortschritt, bis die Änderung gespeichert ist.

   ![Dialog „Änderungen speichern“ mit der Änderung „Schwierigkeit“ von Einfach auf Normal; die Auswahl unter „Beim Speichern“ (1) und der Button „Stoppen, speichern und starten“ (2) sind markiert](images/02-aenderungen-speichern.webp)

Hat Dein Server noch nie gestartet, gibt es die `server.properties` noch nicht und der Config-Editor kann die Einstellung nicht anzeigen. Klicke dann auf **Server starten**. Sobald die Datei angelegt ist, lädt der Config-Editor die Einstellungen automatisch.

> [!NOTE]
> Siehst Du **Config-Editor** nicht in der Seitenleiste, fehlt Dir im Team das Recht **Config-Editor**.

## Schwierigkeitsgrad manuell in der server.properties ändern

> [!WARNING]
> Bearbeite die `server.properties` nur, während Dein Server gestoppt ist. Der Server überschreibt die Datei beim Stoppen, Änderungen an der laufenden Datei gehen dabei verloren.

1. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

2. **server.properties öffnen**\
   Klicke in der linken Seitenleiste auf **Datei-Browser** und öffne die Datei `server.properties` mit einem Doppelklick. Es öffnet sich der Dialog **Datei bearbeiten**. Alternativ verbindest Du Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server und öffnest die Datei dort.

3. **Eintrag suchen**\
   Suche nach folgendem Eintrag:

   ```properties
   difficulty=easy
   ```

4. **Wert ändern**\
   Ersetze den Wert durch `peaceful`, `easy`, `normal` oder `hard`, zum Beispiel:

   ```properties
   difficulty=hard
   ```

   ![Dialog „Datei bearbeiten“ mit der server.properties und der Zeile difficulty=hard, der Button „Speichern“ ist markiert](images/03-server-properties-difficulty.webp)

5. **Server starten**\
   Speichere die Datei und starte Deinen Server.

Minecraft schreibt die `server.properties` beim Start neu und sortiert sie. Eigene Kommentare in der Datei gehen dabei verloren.

> [!TIP]
> Wie Du weitere Einstellungen änderst und was die Speicheroptionen bedeuten, erfährst Du in der Anleitung zum [Config-Editor](/tutorials/gameserver/use-config-editor). Wenn etwas nicht klappt, öffne im Dashboard ein Support-Ticket.
