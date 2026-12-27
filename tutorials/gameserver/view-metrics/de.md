---
slug: "metriken-ansehen"
language: "de"
title: "So siehst Du die Metriken Deines Gameservers an"
description: "CPU, RAM, Speicherplatz, Spieler und Datenverkehr Deines Gameservers über Zeit auswerten"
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
short_title: "Metriken ansehen"
sort: 17
related: ["gameserver/change-resources", "gameserver/change-performance-class", "gameserver/server-overview-and-power", "gameserver/set-up-scheduled-tasks"]
---

In der Verwaltung Deines Servers findest Du unter **Metriken** Diagramme zur Auslastung Deines Gameservers. Dort siehst Du, wie stark CPU, Arbeitsspeicher und Speicherplatz genutzt werden, wie viele Spieler online waren und wie viele Daten Dein Server empfängt und verschickt. So erkennst Du Engpässe und kannst entscheiden, ob Dein Server mehr Ressourcen braucht.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 5:34](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=334s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

> [!NOTE]
> Für die Metriken brauchst Du in Deinem Team das Recht **Metriken**. Ohne dieses Recht ist der Eintrag in der Seitenleiste ausgegraut.

## Metriken öffnen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Metriken auswählen**\
   Klicke in der linken Seitenleiste auf **Metriken**. Neben dem Titel siehst Du, welcher Zeitraum gerade angezeigt wird, z.B. „Letzte 7 Tage“.

Hat Dein Server noch nicht lange genug Werte gesammelt, zeigt ein Diagramm „Noch nicht genug Daten“. Sobald genug Messwerte vorliegen, erscheint dort der Verlauf.

## Zeitraum und Werte wählen

Über die Schaltflächen **Stunde** bis **Jahr** legst Du fest, welchen Zeitraum die Diagramme zeigen. Beim Öffnen ist **Woche** ausgewählt.

![Kopf der Seite „Metriken“ mit „Letzte 7 Tage“, den Schaltflächen Stunde bis Jahr mit gewählter „Woche“ (1) und Ø, Max und Min mit gewähltem „Max“ (2)](images/01-zeitraum-und-werte.webp)

| Schaltfläche | Zeitraum |
| ------------ | -------- |
| **Stunde** | Letzte Stunde |
| **Tag** | Letzte 24 Stunden |
| **Woche** | Letzte 7 Tage |
| **Monat** | Letzte 30 Tage |
| **Jahr** | Letzte 12 Monate |

Mit den Schaltflächen **Ø**, **Max** und **Min** wählst Du, welcher Wert in den Diagrammen dargestellt wird. Beim Öffnen ist **Max** ausgewählt.

- **Ø:** der Durchschnitt
- **Max:** der höchste Wert
- **Min:** der niedrigste Wert

Beim Zeitraum **Stunde** steht **Min** nicht zur Verfügung. Wechselst Du dorthin, während **Min** aktiv ist, zeigen die Diagramme den Durchschnitt.

> [!TIP]
> Der Durchschnitt zeigt Dir die normale Auslastung. Mit **Max** erkennst Du kurze Spitzen, die im Durchschnitt untergehen, z.B. wenn viele Spieler gleichzeitig online sind.

## Die Diagramme

Unter dem Titel der Diagramme für CPU, Arbeitsspeicher, Speicherplatz und Spieler siehst Du zusätzlich den Durchschnitt (Ø), das Minimum (Min) und das Maximum (Max) für den gewählten Zeitraum. War Dein Server im Zeitraum am Limit, steht dort stattdessen, wie oft und wie lange insgesamt, z.B. „2-mal am Limit in den letzten 7 Tagen • insgesamt 4 Std. 22 Min.“.

| Diagramm | Was es zeigt |
| -------- | ------------ |
| **Rechenleistung (CPU)** | Wie viel Rechenleistung Dein Server genutzt hat. 100 % heißt: alles, was er nutzen darf. |
| **Arbeitsspeicher (RAM)** | Wie viel Arbeitsspeicher Dein Server belegt hat, in Gigabyte (GB) |
| **Speicherplatz** | Wie viel Speicherplatz Deine Dateien belegen, in Gigabyte (GB) |
| **Spieler online** | Wie viele Spieler auf Deinem Server gespielt haben |
| **Datenverkehr** | Wie viele Daten Dein Server empfängt (**Eingehend**) und verschickt (**Ausgehend**), in MiB/s |

Das Diagramm **Spieler online** erscheint nur bei Spielen, deren Spielerzahl sich abfragen lässt.

## Markierungen „Am Limit“

In den Zeiträumen **Tag**, **Woche** und **Monat** markieren die Diagramme Stellen, an denen Dein Server an seine Grenzen gekommen ist:

- **Rechenleistung (CPU):** Farbige, nummerierte Bereiche mit der Legende **Am Limit** zeigen, wann Dein Server längere Zeit fast seine ganze Rechenleistung genutzt hat. Unter dem Diagramm steht, was „Am Limit“ genau bedeutet.
- **Arbeitsspeicher (RAM):** Markierte Bereiche zeigen, wann der Arbeitsspeicher voll war.
- **Speicherplatz:** Ein Bereich zeigt, seit wann Dein Speicherplatz fast voll ist. Die Beschriftung nennt die Schwelle in Prozent.
- **Spieler online:** Gestrichelte Linien markieren die Zeitpunkte, an denen die CPU am Limit war. So siehst Du, wie viele Spieler gerade online waren.

![Diagramm „Rechenleistung (CPU)“ der letzten 7 Tage mit der Zeile „2-mal am Limit in den letzten 7 Tagen • insgesamt 4 Std. 22 Min.“, zwei orange hinterlegten, nummerierten Bereichen und der markierten Legende mit dem Eintrag „Am Limit“](images/02-cpu-am-limit.webp)

Fährst Du mit der Maus über eine Markierung, siehst Du Uhrzeit, Dauer und weitere Details. Auf dem Smartphone tippst Du dafür auf die nummerierte Markierung.

## Metriken richtig deuten

Die Diagramme helfen Dir, Probleme einer Ursache zuzuordnen:

- **Arbeitsspeicher dauerhaft am Limit:** Laggt Dein Server oder stürzt er ab und liegt der RAM-Verbrauch dabei nahe am Maximum, braucht Dein Server vermutlich mehr Arbeitsspeicher. Eine schnellere Klasse ändert daran nichts.
- **Hohe CPU-Auslastung:** Ist die Rechenleistung häufig voll ausgelastet, z.B. wenn viele Spieler online sind, kann eine schnellere Klasse helfen.
- **Speicherplatz fast voll:** Wächst der belegte Speicherplatz stetig, lösche nicht mehr benötigte Dateien oder erweitere den Speicherplatz.
- **Spieler und Auslastung vergleichen:** Vergleiche das Diagramm **Spieler online** mit CPU und RAM. So siehst Du, ab wie vielen Spielern Dein Server an seine Grenzen kommt.

> [!NOTE]
> Je nach Auslastung zeigt Dir die Seite unter einem Diagramm auch eine Empfehlung, z.B. für mehr Arbeitsspeicher oder eine andere Klasse. Beim Diagramm **Rechenleistung (CPU)** kann außerdem stehen, in welcher Klasse Dein Server läuft, z.B. „Dein Server läuft in der Klasse Standard.“, zusammen mit dem Link **Klassen vergleichen**.

## Ressourcen anpassen

Hast Du eine E-Mail zu einer Ressourcen-Warnung bekommen, erfährst Du unter [Auf eine Ressourcen-Warnung reagieren](/tutorials/general/understand-monitoring-warnings), was sie bedeutet.

Zeigen die Metriken, dass Deinem Server Ressourcen fehlen, kannst Du sie direkt im Dashboard anpassen:

- **Mehr Arbeitsspeicher oder Speicherplatz:** Klicke in der Kopfzeile Deines Servers auf das Symbol **Ressourcen ändern** oder wähle unter **Aktionen** den Eintrag **Ressourcen ändern**. Alternativ findest Du in der **Übersicht** bei **Ressourcennutzung** den Link **Ressourcen ändern**. Mehr dazu unter [Ressourcen ändern](/tutorials/gameserver/change-resources).
- **Mehr Rechenleistung:** Reicht die Rechenleistung nicht aus, wähle unter **Aktionen** den Eintrag **Klasse wechseln**. Mehr dazu unter [Performance-Klasse wechseln](/tutorials/gameserver/change-performance-class).

> [!TIP]
> Prüfe die Metriken nach einer Änderung über einige Tage erneut. So siehst Du, ob die neuen Ressourcen zu Deiner Spielerzahl passen.
