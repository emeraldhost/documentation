---
slug: "monitoring-warnungen-verstehen"
language: "de"
title: "So reagierst Du auf eine Ressourcen-Warnung"
description: "Monitoring-E-Mails zu CPU, Arbeitsspeicher, Speicherplatz und Traffic Deines Gameservers oder Rootservers verstehen und die Ursache beheben"
tags: []
date: "2026-12-01"
visibility: "public"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Ressourcen-Warnung verstehen"
sort: 3
related: ["gameserver/view-metrics", "gameserver/change-resources", "rootserver/dashboard/understand-traffic", "general/account/manage-notifications"]
---

Wir überwachen die Auslastung Deiner Gameserver und Rootserver. Bleibt ein Wert über längere Zeit an seiner Grenze, bekommst Du eine **Monitoring-Warnung** per E-Mail, z.B. mit dem Betreff „Arbeitsspeicher am Limit: <Servername>“. Diese Anleitung erklärt Dir, was in der E-Mail steht und wie Du die Ursache findest und behebst.

## Welche Werte überwacht werden

| Messwert | Gameserver | Rootserver |
| --- | --- | --- |
| **CPU** | E-Mail | E-Mail, der Server kann gesperrt werden und Du bekommst ein Support-Ticket |
| **Arbeitsspeicher** | E-Mail | E-Mail |
| **Speicherplatz** | E-Mail | E-Mail |
| **Ausgehender Traffic** | – | E-Mail, das Netzwerk wird gedrosselt |

- **Keine Warnung bei kurzen Spitzen:** Bei CPU, Arbeitsspeicher und Speicherplatz zählt die Auslastung über mehrere Tage. Beim ausgehenden Traffic eines Rootservers zählt die letzte Stunde.
- **Eine E-Mail pro Überschreitung:** Bleibt ein Wert über der Grenze, bekommst Du keine weitere E-Mail dazu, bis er wieder im normalen Bereich lag.
- **Empfänger:** Die E-Mails gehen an den Inhaber des Teams, dem der Server gehört.

Bei einem Gameserver ändern wir nichts am Server, die E-Mail ist ein Hinweis für Dich. Für TeamSpeak-Server gibt es diese Warnungen nicht.

## Was in der E-Mail steht

Die E-Mail beginnt mit einem Satz, der Messwert und Zeitraum nennt, z.B. dass der Arbeitsspeicher „im Schnitt“ oder „zeitweise“ über der Grenze lag. Darunter folgt eine Übersicht:

| Zeile | Bedeutung |
| --- | --- |
| **Metrik** | Der betroffene Messwert, z.B. Arbeitsspeicher (RAM) |
| **Schwellenwert** | Die Grenze, die überschritten wurde |
| **Durchschnitt** oder **Höchstwert** | Der gemessene Wert im Zeitraum |
| **Zeitraum** | Von wann bis wann gemessen wurde |
| **Ergriffene Maßnahmen** | Was wir an Deinem Server geändert haben. Die Zeile fehlt, wenn nichts geändert wurde. |

Danach folgt ein Tipp, was Du zuerst prüfen solltest. Je nach Auslastung enthält die E-Mail zusätzlich eine Empfehlung für Deinen Server. Mit **Server verwalten** öffnest Du direkt die Verwaltung des Servers. Wurde ein Support-Ticket erstellt, findest Du außerdem die Schaltfläche **Support-Ticket ansehen**.

## Ergriffene Maßnahmen bei Rootservern

Bei zwei Warnungen greift das Monitoring bei Rootservern selbst ein:

- **CPU dauerhaft voll ausgelastet**\
  Dein Server wird gesperrt, und wir erstellen ein Support-Ticket für Dich. In der Glocke siehst Du dazu „Server gesperrt“. Antworte auf das Ticket, dann schauen wir uns die Ursache gemeinsam mit Dir an und geben den Server wieder frei.

  > [!WARNING]
  > Beim Sperren wird Dein Server sofort hart gestoppt und ist nicht mehr erreichbar. Nicht gespeicherte Daten können dabei verloren gehen. Nach der Freigabe bleibt der Server ausgeschaltet, starte ihn dann in der **Übersicht** wieder.

- **Sehr hoher ausgehender Traffic**\
  Die Netzwerkgeschwindigkeit Deines Servers wird gedrosselt. In der Glocke siehst Du dazu „Netzwerk gedrosselt“. Wann die Drosselung endet, erfährst Du unter [Traffic verstehen](/tutorials/rootserver/dashboard/understand-traffic).

Eine Sperre hebt das Monitoring nicht selbst auf. Geben wir Deinen Server nach der Prüfung wieder frei, zeigt Dir die Glocke „Server entsperrt“. Endet eine Drosselung, siehst Du „Netzwerkdrosselung aufgehoben“.

## Wenn die Werte wieder normal sind

Liegt der Wert wieder im normalen Bereich, bekommst Du eine zweite E-Mail mit dem Betreff „Monitoring-Verstoß behoben: <Metrik> auf <Servername>“. Sie nennt die **Metrik**, den Zeitpunkt unter **Behoben am** und unter **Durchgeführte Maßnahmen** alles, was dabei wieder aufgehoben wurde. Bei einer Sperre kommt diese E-Mail, sobald wir den Server freigegeben haben.

## Ursache finden und beheben

1. **Metriken öffnen**\
   Öffne über **Server verwalten** die Verwaltung des Servers und klicke in der linken Seitenleiste auf **Metriken**. Wähle einen Zeitraum, der den **Zeitraum** aus der E-Mail abdeckt. Wie Du die Diagramme liest, erfährst Du für Gameserver unter [Metriken ansehen](/tutorials/gameserver/view-metrics) und für Rootserver unter [Übersicht, Start und Stopp](/tutorials/rootserver/dashboard/overview-and-power).

2. **Ursache prüfen**\
   Auf einem Gameserver brauchen oft einzelne Plugins, Mods oder Welten unnötig viel Rechenleistung oder Arbeitsspeicher. Prüfe in der **Konsole**, ob Fehler oder Warnungen auftauchen, siehe [Konsole nutzen](/tutorials/gameserver/use-console). Auf einem Rootserver prüfst Du, welche Programme gerade so viel brauchen.

3. **Speicherplatz freigeben**\
   Ist der Speicherplatz knapp, lösche alte Dateien oder Protokolldateien (Logs), die Du nicht mehr brauchst. Auf einem Gameserver geht das im **Datei-Browser**, siehe [Datei-Browser nutzen](/tutorials/gameserver/use-file-browser).

4. **Ressourcen anpassen**\
   Reicht die Leistung trotzdem nicht, buchst Du unter **Ressourcen ändern** mehr dazu. Für einen Gameserver siehe [Ressourcen ändern](/tutorials/gameserver/change-resources), für mehr Rechenleistung auch [Performance-Klasse wechseln](/tutorials/gameserver/change-performance-class). Für einen Rootserver siehe [Ressourcen ändern und Addons buchen](/tutorials/rootserver/dashboard/change-resources-and-addons).

## E-Mails wiederfinden und Einstellungen

- **E-Mail Log**\
  Alle Monitoring-E-Mails findest Du in Deinem Konto im **E-Mail Log** unter der Kategorie **Monitoring**. Mehr dazu unter [Sitzungen, Anmeldeverlauf und E-Mail Log](/tutorials/general/account/manage-sessions-and-login-history).
- **Benachrichtigungen**\
  In Deinen Benachrichtigungseinstellungen heißen die beiden E-Mails **Monitoring-Warnung** und **Monitoring-Warnung aufgehoben**. Wie Du sie anpasst, erfährst Du unter [Benachrichtigungen verwalten](/tutorials/general/account/manage-notifications).
- **Webhooks**\
  Möchtest Du die Warnungen z.B. in Deinem Discord-Kanal sehen, wähle für Deinen Webhook die Ereignisse **Ressourcen-Grenzwert überschritten** und **Ressourcen-Verletzung behoben**, siehe [Webhooks einrichten](/tutorials/general/account/set-up-webhooks).

> [!TIP]
> Kannst Du Dir die Auslastung nicht erklären, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket) und nenne den Servernamen aus der E-Mail.
