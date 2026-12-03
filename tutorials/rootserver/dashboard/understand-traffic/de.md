---
slug: "traffic-verstehen"
language: "de"
title: "So funktionieren Traffic-Volumen und Drosselung bei Deinem Rootserver"
description: "Monatliches Traffic-Volumen Deines Rootservers verstehen: Anzeige, Benachrichtigungen, Drosselung und monatlicher Neustart"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "rootserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Traffic verstehen"
sort: 8
related: ["rootserver/dashboard/change-resources-and-addons", "rootserver/dashboard/overview-and-power", "general/account/manage-notifications", "rootserver/tips-troubleshooting/create-pcap-file"]
---

**Traffic** ist die Datenmenge, die Dein Rootserver über das Internet empfängt und verschickt. Zu Deinem Paket gehört ein monatliches Traffic-Volumen. Diese Anleitung erklärt Dir, wo Du den Verbrauch siehst, wann Du benachrichtigt wirst und was passiert, wenn das Volumen aufgebraucht ist.

## Verbrauch ansehen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Rootservers. Du landest in der **Übersicht**.

2. **Ressourcennutzung prüfen**\
   In der Box **Ressourcennutzung** zeigt die Zeile **Traffic** den Verbrauch im laufenden Monat und dahinter Dein monatliches Volumen in TB.

   ![Box „Ressourcennutzung“ mit markierter Zeile „Traffic“: 412,37 GB von 20 TB im laufenden Monat verbraucht](images/01-traffic-verbrauch.webp)

Die Zeile **Traffic** erscheint nur, wenn zu Deinem Paket ein Traffic-Volumen gehört. Auch ohne diese Zeile gilt für Deinen Server ein Standard-Volumen, bei dessen Erreichen ebenfalls gedrosselt wird.

So wird gezählt:

- **Eingehend und ausgehend zusammen.** Jede Datenmenge, die Dein Server empfängt oder verschickt, zählt zum Volumen.
- **Pro Kalendermonat.** Gezählt wird vom 1. des Monats an. Am 1. jedes Monats beginnt die Zählung wieder bei null.
- **Aktualisierung alle 5 Minuten.** Der Wert in der Übersicht ist deshalb nie ganz sekundengenau.

> [!NOTE]
> Die Seite **Metriken** zeigt in der Karte **Datenverkehr**, wie schnell Daten gerade fließen, in MiB/s. Das ist eine Geschwindigkeit, keine Menge. Für Dein Volumen zählt nur der Wert in der Zeile **Traffic** der Übersicht.

## Benachrichtigungen

Bei bestimmten Anteilen Deines Volumens bekommst Du eine Benachrichtigung im Dashboard, bei 80 %, 90 % und 100 % zusätzlich eine E-Mail:

| Verbrauch | Benachrichtigung im Dashboard | E-Mail |
| --- | --- | --- |
| 50 % | „Traffic-Nutzung: 50%“ | nein |
| 80 % | „Traffic-Nutzung: 80%“ | ja |
| 90 % | „Traffic-Warnung: 90%“ | ja |
| 95 % | „Traffic-Warnung: 95%“ | nein |
| 100 % | „Traffic-Limit erreicht“ | ja |

Die Benachrichtigungen gehen an den Inhaber des Teams, dem der Server gehört. Überschreitest Du mehrere Stufen auf einmal, bekommst Du nur eine Benachrichtigung für die höchste Stufe, mit E-Mail, wenn eine der übersprungenen Stufen eine E-Mail auslöst. Welche Benachrichtigungen Du allgemein erhältst, erfährst Du unter [Benachrichtigungen verwalten](/tutorials/general/account/manage-notifications).

## Drosselung bei 100 %

Ist Dein Volumen aufgebraucht, wird die Netzwerkgeschwindigkeit Deines Servers auf 10 Mbit/s gedrosselt. Dein Server bleibt erreichbar und läuft weiter, Daten fließen aber deutlich langsamer.

Die Drosselung endet automatisch:

- **zu Beginn des nächsten Monats**, wenn die Zählung am 1. wieder bei null beginnt, oder
- **sobald Dein Volumen größer ist als Dein Verbrauch**, z.B. nachdem Du mehr Traffic gebucht hast. Das wird bei der nächsten Aktualisierung erkannt, also innerhalb von etwa 5 Minuten.

> [!WARNING]
> Die Meldung „Traffic-Limit erreicht“ empfiehlt, zusätzlichen Traffic zu kaufen. Ob und wie Du für Deinen Server mehr Traffic buchen kannst, hängt von Deinem Paket ab, siehe den nächsten Abschnitt. Gibt es dort keine Möglichkeit, endet die Drosselung mit dem Monatswechsel.

## Mehr Traffic buchen

Mehr Volumen bekommst Du auf zwei Wegen, sofern Dein Paket sie anbietet:

- **Ressourcen ändern**\
  Öffne in der Kopfzeile **Ressourcen ändern**. Bietet Dein Paket dort eine Einstellung für Traffic an, kannst Du das Volumen erhöhen.
- **Addons**\
  Öffne das Dropdown **Aktionen** und wähle **Addons**, falls der Eintrag angezeigt wird. Dort ist Traffic eventuell als Addon buchbar.

Mehr Traffic ist kostenpflichtig. Den Preis und den heute fälligen Betrag siehst Du im Dialog, bevor Du bestätigst.

Eine Änderung am Traffic-Volumen ist reine Abrechnung: Dein Server wird dafür nicht neu gestartet. Wie Du Ressourcen änderst und Addons buchst, erfährst Du unter [Ressourcen ändern und Addons buchen](/tutorials/rootserver/dashboard/change-resources-and-addons).

## Drosselung bei sehr hohem ausgehenden Datenverkehr

Unabhängig von Deinem Volumen wird auch sehr hoher ausgehender Datenverkehr überwacht. Bleibt er eine Stunde lang sehr hoch, nahe an der Netzwerkanbindung Deines Servers, kann Dein Netzwerk ebenfalls auf 10 Mbit/s gedrosselt werden. Kurze Spitzen lösen das nicht aus. Du bekommst dazu eine E-Mail. Liegt Dein Monatsverbrauch unter 100 %, wird diese Drosselung bei der nächsten Aktualisierung wieder aufgehoben. Was in dieser E-Mail steht, erfährst Du unter [Auf eine Ressourcen-Warnung reagieren](/tutorials/general/understand-monitoring-warnings).

Hast Du ungewöhnlich hohen Datenverkehr, den Du Dir nicht erklären kannst, prüfe, welche Programme auf Deinem Server Daten verschicken. Einen Mitschnitt des Datenverkehrs erstellst Du mit einer PCAP-Datei, siehe [PCAP-Datei erstellen](/tutorials/rootserver/tips-troubleshooting/create-pcap-file).

Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket) und nenne die Server-ID.
