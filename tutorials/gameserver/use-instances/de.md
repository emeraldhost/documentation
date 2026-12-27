---
slug: "instanzen-nutzen"
language: "de"
title: "So nutzt Du Instanzen auf Deinem Gameserver"
description: "Mehrere Spiel-Instanzen auf einem Gameserver anlegen, umbenennen und zwischen ihnen wechseln"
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
short_title: "Instanzen nutzen"
sort: 20
related: ["gameserver/create-backup", "gameserver/server-overview-and-power", "gameserver/change-resources", "gameserver/valheim/enable-bepinex"]
---

Mit **Instanzen** legst Du mehrere Spiel-Instanzen auf einem Server an. So kannst Du zwischen verschiedenen Welten und Speicherständen wechseln, Instanzen umbenennen oder neu installieren, ohne dass dabei Daten verloren gehen.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 3:25](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=205s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

Dabei musst Du nicht beim gleichen Spiel bleiben: Beim Anlegen kannst Du jedes Spiel auswählen, z.B. eine Instanz mit Valheim auf einem Minecraft Server.

## Instanz-Plätze

Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Instanzen**. Auf der Seite **Spiel-Instanzen** siehst Du oben, wie viele Instanzen Du noch anlegen kannst, z.B. „nur noch 1 Instanz möglich“. Sind alle Plätze belegt, kannst Du sie über **Instanz-Plätze erweitern** aufstocken.

In der Tabelle siehst Du alle Instanzen mit **Name**, **Produkt**, **Größe**, **Status** (z.B. **Aktiv** oder **Archiviert**) und dem Datum, an dem sie **Erstellt** wurden.

![Seite „Spiel-Instanzen“ mit der markierten Anzeige der freien Instanz-Plätze (1), dem markierten Button „Instanz erstellen“ (2) und der Tabelle mit der aktiven Instanz „Pixelschmiede Survival“ und der archivierten Instanz „Modpack Test“, deren Menü (…) markiert ist (3)](images/01-instanzen-tabelle.webp)

## Instanz erstellen

1. **Instanzen öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Instanzen**.

2. **Instanz erstellen**\
   Klicke auf **Instanz erstellen**. Es öffnet sich der Dialog **Neue Instanz**.

3. **Spiel auswählen**\
   Suche im Schritt **Spiel auswählen** nach dem gewünschten Spiel oder grenze die Auswahl über den Filter **Alle Plattformen** ein. Wähle das Spiel aus und klicke auf **Weiter**.

   ![Dialog „Neue Instanz“, Schritt „Spiel auswählen“: die Suche nach „Minecraft Java“ samt Filter „Alle Plattformen“ (1) und die Karte „Minecraft Java Edition“ (2) sind markiert](images/02-spiel-auswaehlen.webp)

4. **Instanz konfigurieren**\
   Gib im Schritt **Konfiguration** einen Namen für die Instanz ein. Lege anschließend mit den Schiebereglern **Arbeitsspeicher** und **Speicherplatz** fest, wie viele Ressourcen die Instanz bekommt. Unten siehst Du, ob sich Dein **Monatspreis** dadurch ändert. Klicke dann auf **Weiter**.

   ![Dialog „Neue Instanz“, Schritt „Konfiguration“: der markierte Name der Instanz (1), der markierte Regler „Arbeitsspeicher“ auf 4 GB (2) und unten der markierte „Monatspreis“ mit „Keine Änderung“ (3)](images/03-konfiguration.webp)

   > [!NOTE]
   > Welche Werte Du einstellen kannst, hängt vom Spiel ab.

5. **Zahlung**\
   Wird die neue Konfiguration teurer, kommt der Schritt **Zahlung**. Dort zahlst Du den anteiligen Betrag für die Restlaufzeit. Wird sie günstiger, bekommst Du stattdessen eine Gutschrift. Bleibt der Preis gleich, entfällt dieser Schritt.

6. **Instanz anlegen**\
   Prüfe in der **Übersicht** Deine Auswahl und klicke auf **Erstellen**. Die Instanz wird danach automatisch eingerichtet, das kann einige Minuten dauern.

## Instanz wechseln

Welche Instanz aktiv ist, zeigt auf der Seite **Spiel-Instanzen** die Spalte **Status** (**Aktiv**). Auch in der **Übersicht** siehst Du sie im Kasten **Aktuelle Instanz**. Zur Seite **Spiel-Instanzen** kommst Du außerdem so:

- Klicke in der Kopfzeile Deines Servers auf das Symbol **Instanz wechseln** oder
- öffne das Dropdown **Aktionen** und wähle **Instanz wechseln** oder
- klicke im Kasten **Aktuelle Instanz** auf **Alle Instanzen anzeigen**.

So wechselst Du auf eine archivierte Instanz:

1. **Wechsel starten**\
   Klicke auf der Seite **Spiel-Instanzen** in der Zeile der gewünschten Instanz auf das Menü (**…**) und wähle **Wechseln zu**. Alternativ klickst Du im Kasten **Aktuelle Instanz** neben einer weiteren Instanz auf **Aktivieren**. Es öffnet sich der Dialog **Instanz wechseln**.

   ![Geöffnetes Menü (…) der archivierten Instanz „Modpack Test“ mit dem markierten Eintrag „Wechseln zu“](images/04-menue-wechseln-zu.webp)

2. **Wechsel prüfen**\
   Im Schritt **Bestätigung** siehst Du unter **Aktueller Server** Deine aktuelle Instanz und daneben die **Ziel-Instanz**, jeweils mit Monatspreis. Darunter steht unter **Instanz-Name** der Name der Instanz. Unten im Dialog steht, ob Du etwas zahlst (**Zu zahlen**), eine **Gutschrift** bekommst oder ob **Keine zusätzlichen Kosten** anfallen. Ein Aufpreis gilt anteilig für die Restlaufzeit.

   ![Dialog „Instanz wechseln“, Schritt „Bestätigung“: links der aktuelle Server mit Minecraft Java Edition, rechts die markierte „Ziel-Instanz“ mit Produkt und Monatspreis (1), darunter der Instanz-Name „Modpack Test“, unten der markierte Hinweis „Keine zusätzlichen Kosten“ (2)](images/05-instanz-wechseln.webp)

3. **Bezahlen**\
   Musst Du etwas zahlen, wählst Du im Schritt **Zahlung** Deine Zahlungsmethode. Ohne Aufpreis entfällt dieser Schritt.

4. **Wechsel abschließen**\
   Klicke auf **Instanz wechseln**. Du siehst nun den Fortschritt, z.B. **Aktuelle Instanz wird archiviert**, **Ziel-Instanz wird installiert** und **Instanz-Daten werden wiederhergestellt**. Ist der Wechsel abgeschlossen, lädt die Seite neu.

> [!TIP]
> Erstelle vor einem Wechsel ein Backup, damit Du im Zweifel auf einen früheren Stand zurückgreifen kannst. Wie das geht, erfährst Du unter [Backup erstellen](/tutorials/gameserver/create-backup).

## Instanz umbenennen

1. **Menü öffnen**\
   Klicke auf der Seite **Spiel-Instanzen** in der Zeile der Instanz auf das Menü (**…**).

2. **Umbenennen**\
   Wähle **Umbenennen**, gib im Dialog **Instanz umbenennen** den neuen Namen ein und bestätige mit **Umbenennen**.
