---
slug: "benachrichtigungen-einstellen"
language: "de"
title: "So stellst Du Deine Benachrichtigungen ein"
description: "Festlegen, welche Meldungen per E-Mail und im Dashboard ankommen, die Glocke nutzen und Wartungs- und Störungsmeldungen verstehen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Benachrichtigungen einstellen"
sort: 8
related: ["general/account/dashboard-overview", "general/account/set-up-webhooks", "general/account/manage-sessions-and-login-history", "general/billing/expiry-and-deletion"]
---

Unter **Benachrichtigungen** legst Du fest, worüber wir Dich per E-Mail informieren und was Du nur im Dashboard siehst. Außerdem zeigt Dir diese Anleitung, wie Du die Glocke im Dashboard nutzt und wo Du Ankündigungen zu Wartungen und Störungen findest.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 2:52](https://www.youtube.com/watch?v=_H234hyZNR0&t=172s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=_H234hyZNR0

## Wo Benachrichtigungen ankommen

Jede Benachrichtigung kann auf zwei Wegen zu Dir kommen:

| Kanal | Wo Du sie siehst |
| --- | --- |
| **E-Mail** | In Deinem Postfach. Gut für alles, worauf Du reagieren solltest. |
| **Dashboard** | Unter der Glocke oben rechts im Dashboard. Du liest sie beim nächsten Besuch. |

Einige Nachrichten kommen immer an und lassen sich nicht abschalten, z.B. zu Anmeldung und Kontosicherheit (Passwort geändert, Zwei-Faktor-Anmeldung aktiviert oder deaktiviert, Sitzung beendet), zur Bestätigung Deiner E-Mail-Adresse, zur Kontolöschung oder wenn Rechnungsdaten bei einer automatischen Verlängerung fehlen. Du erkennst sie am Schloss im jeweiligen Bereich.

## Benachrichtigungen öffnen

1. **Konto öffnen**\
   Klicke oben rechts auf Deinen Avatar und wähle **Konto**.

2. **Benachrichtigungen wählen**\
   Klicke in der Seitenleiste Deines Kontos unter **Aktivität** auf **Benachrichtigungen**.

Oben siehst Du in der Box **Dein Stand**, wie viele Meldungen per E-Mail und im Dashboard eingeschaltet sind und wie viele immer ankommen.

> [!NOTE]
> Es gibt keinen Speichern-Button. Jede Änderung speichert das Dashboard automatisch. Klappt das einmal nicht, erscheint „Die Einstellung konnte nicht gespeichert werden. Bitte versuche es erneut.“

## Voreinstellung wählen

Für die meisten reicht eine **Voreinstellung**. Klicke dafür auf eine der drei Karten:

![Bereich „Voreinstellung“ mit den drei markierten Karten „Empfohlen“ (aktiv), „Nur Wichtiges“ und „Alles“](images/01-voreinstellung-waehlen.webp)

| Voreinstellung | Was Du bekommst |
| --- | --- |
| **Empfohlen** | Unser Standard. E-Mails zu Laufzeit, Zahlungen und Support. Backups, Server-Aktionen und Domain-Technik nur im Dashboard. |
| **Nur Wichtiges** | E-Mails nur, wenn etwas abläuft, fehlschlägt oder Du reagieren musst. Alles andere siehst Du im Dashboard. |
| **Alles** | Jede Meldung zusätzlich per E-Mail, auch Backups, Neuinstallationen und Bestätigungen. |

Bei allen drei Voreinstellungen ist jede Meldung im Dashboard eingeschaltet. Änderst Du danach einzelne Schalter, steht über den Karten **Eigene Auswahl**. Mit **Auf Empfohlen zurücksetzen** in der Box **Dein Stand** kehrst Du jederzeit zum Standard zurück.

## Einzelne Bereiche anpassen

Unter **Bereiche** sind alle Meldungen in fünf Gruppen sortiert: **Server**, **Domains**, **Bestellungen & Zahlungen**, **Support & Teams** und **Konto & Sicherheit**.

1. **Ganzen Bereich schalten**\
   In jeder Zeile eines Bereichs findest Du einen Schalter für **E-Mail** und einen für **Dashboard**. Damit schaltest Du alle Meldungen dieses Bereichs im jeweiligen Kanal auf einmal an oder aus.

   ![Zugeklappter Bereich „Server“ unter Bereiche mit den Spalten E-Mail und Dashboard: markiert der Schalter für E-Mail (1) und für Dashboard (2), beide für Schritt 1, und der Pfeil zum Aufklappen (3) für Schritt 2](images/01-bereich-schalten.webp)

2. **Bereich aufklappen**\
   Klicke auf den Namen des Bereichs oder auf den Pfeil daneben. Die einzelnen Meldungen erscheinen, sortiert in Untergruppen wie **Laufzeit & Bereitstellung** oder **Backups**. Beim Öffnen der Seite ist der erste Bereich, **Server**, schon aufgeklappt. Es ist immer nur ein Bereich aufgeklappt.

3. **Einzelne Meldung schalten**\
   Schalte für jede Meldung **E-Mail** und **Dashboard** getrennt an oder aus.

Ein paar Beispiele, die Du gezielt einschalten kannst:

- **Server läuft ab**: Hinweis, bevor einer Deiner Server abläuft.
- **Backup fehlgeschlagen**: Ein Backup konnte nicht erstellt werden.
- **Zeitplan fehlgeschlagen**: Eine geplante Aufgabe konnte nicht ausgeführt werden.
- **Neue Anmeldung erkannt**: Jemand hat sich von einem neuen Gerät angemeldet.

Hier findest Du einige weitere Meldungen:

| Meldung | Bereich → Untergruppe | Wann sie kommt |
| --- | --- | --- |
| **Zahlungsmethode läuft ab** | **Bestellungen & Zahlungen** → **Zahlungsmethoden** | Bevor eine hinterlegte Zahlungsmethode abläuft, siehe [Zahlungsmethoden hinterlegen](/tutorials/general/billing/manage-payment-methods). |
| **Geburtstagsgeschenk** und **Geburtstagsgeschenk läuft ab** | **Bestellungen & Zahlungen** → **Gutscheine & Prämien** | Wenn wir Dir zum Geburtstag ein Geschenk machen und bevor es abläuft. |
| **Monitoring-Warnung**, **Monitoring-Warnung aufgehoben** und **Traffic-Limit erreicht** | **Server** → **Auslastung & Empfehlungen** | Wenn ein Server einen Grenzwert im Monitoring überschreitet, ihn wieder einhält oder wegen hohem Traffic gedrosselt wurde. |

E-Mails zu Monitoring-Warnungen findest Du später im **E-Mail Log** unter der Kategorie **Monitoring**. Wie das E-Mail Log funktioniert, steht unter [Sitzungen und Anmeldeverlauf prüfen](/tutorials/general/account/manage-sessions-and-login-history).

> [!WARNING]
> Schaltest Du Hinweise wie **Server läuft ab** oder **Domain läuft ab** per E-Mail ab, siehst Du sie nur noch im Dashboard. Läuft ein Server ab, ohne dass Du es bemerkst, kann er nach einiger Zeit gelöscht werden. Lass diese Meldungen deshalb per E-Mail an. Mehr dazu unter [Ablauf und Löschung](/tutorials/general/billing/expiry-and-deletion).

> [!TIP]
> Möchtest Du Meldungen auch in Discord, Slack, Microsoft Teams oder Telegram bekommen, richte einen Webhook ein. Wie das geht, erfährst Du unter [Webhooks einrichten](/tutorials/general/account/set-up-webhooks).

## Die Glocke nutzen

Neue Benachrichtigungen erscheinen kurz als Hinweis im Dashboard und landen unter der Glocke oben rechts. Ein Klick auf die Glocke öffnet zwei Tabs:

![Geöffnete Glocke oben rechts mit den markierten Tabs „Benachrichtigungen“ und „Neuigkeiten“ (1), darunter ungelesene Meldungen wie „Server läuft ab“, rechts das Symbol „Alle als gelesen markieren“ und unten der Button „Alle anzeigen“](images/02-glocke-tabs.webp)

- **Benachrichtigungen**: Meldungen zu Deinen Servern, Domains, Zahlungen, Tickets und Deinem Konto.
- **Neuigkeiten**: Ankündigungen von uns, z.B. zu Wartungen und Störungen.

Mit **Alle als gelesen markieren** setzt Du alle Meldungen eines Tabs auf gelesen.

### Alle Benachrichtigungen ansehen

Klicke im Tab **Benachrichtigungen** auf **Alle anzeigen**. Es öffnet sich die Seite **Benachrichtigungen** mit allen Meldungen eines Jahres.

- Über das Auswahlfeld rechts wechselst Du das Jahr.
- Mit dem Feld **Suchen...** filterst Du nach Titel, Ressource, Team oder auslösendem Nutzer.
- Die Tabelle zeigt **Titel**, **Ressource**, **Ausgelöst von** und **Datum**.

## Ankündigungen, Wartungen und Störungen

Wichtige Neuigkeiten, geplante Wartungen und Störungen kündigen wir im Tab **Neuigkeiten** und als Banner oben auf den Seiten des Dashboards an. Betrifft eine Meldung einen bestimmten Server, siehst Du sie auch in seiner Verwaltung.

Eine Wartung durchläuft dabei mehrere Stufen, z.B. **Geplante Wartung**, **Wartung läuft gerade** und **Wartung abgeschlossen**. Bei einer Störung lautet die Meldung **Störung auf Deinem Hostsystem**, sobald sie behoben ist **Störung behoben**.

1. **Details öffnen**\
   Klicke auf ein Banner oder auf eine Meldung im Tab **Neuigkeiten**. Die Details zeigen **Zeitraum**, **Betroffene Server** und **Verlauf** der Meldung.

2. **Statusseite öffnen**\
   Über **Zur Statusseite** gelangst Du zu unserer Statusseite unter <https://status.emeraldhost.de/>.

3. **Banner ausblenden**\
   Manche Banner kannst Du mit dem X (**Meldung ausblenden**) schließen. Stehen mehr Meldungen an, als Platz ist, öffnest Du die übrigen über **+… weitere**.

> [!NOTE]
> Während einer Wartung sind Aktionen an den betroffenen Servern kurzzeitig gesperrt. Fährst Du mit der Maus über einen gesperrten Button, erscheint „Wartung läuft gerade, Aktionen sind kurzzeitig nicht verfügbar.“

### Alle Ankündigungen ansehen

Klicke im Tab **Neuigkeiten** auf **Alle ansehen**. Die Seite **Ankündigungen** zeigt alle Meldungen für Dein Konto, auch ältere und bereits beendete. Du filterst sie nach **Art** (**Neuigkeiten**, **Status**, **Game-Update**), nach **Schweregrad** (**Info**, **Warnung**, **Kritisch**) oder mit **Nur ungelesene**.

Über neue Ankündigungen informieren wir Dich mit der Meldung **Neue Ankündigung** nur im Dashboard, nicht per E-Mail. Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
