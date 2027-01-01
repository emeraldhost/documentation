---
slug: "support-ticket-erstellen"
language: "de"
title: "So erstellst und verwaltest Du ein Support-Ticket"
description: "Ein Support-Ticket mit passender Kategorie, verknüpftem Server und Dateianhängen erstellen, antworten, teilen und schließen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Support-Ticket erstellen"
sort: 2
related: ["general/teams/manage-roles-and-permissions", "general/teams/create-and-switch-teams", "general/account/manage-notifications"]
---

Kommst Du allein nicht weiter, schreibst Du unserem Support über ein **Support-Ticket**. Ein Ticket ist eine Unterhaltung mit unserem Team, die im Dashboard gespeichert bleibt. Hier erfährst Du, wie Du ein Ticket erstellst, damit wir Dir schnell helfen können, und wie Du es danach verwaltest.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 0:53](https://www.youtube.com/watch?v=HRHANP2cvR4&t=53s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=HRHANP2cvR4

## Voraussetzungen

Ein Ticket wird in Deinem aktuellen Team erstellt. Deine eigenen Tickets siehst Du in jedem Team, Tickets anderer Mitglieder nur, wenn sie für das Team freigegeben sind. Als Inhaber eines Teams kannst Du immer Tickets erstellen. Als Mitglied brauchst Du diese Rechte:

| Recht | Wofür |
| --- | --- |
| **Tickets erstellen** | Neue Tickets erstellen. Ohne dieses Recht fehlt **Ticket erstellen** in der Seitenleiste. |
| **Tickets anzeigen** | Eigene und für das Team freigegebene Tickets ansehen. |
| **Antworten & schließen** | Auf Tickets antworten und eigene Tickets schließen oder erneut öffnen. |

Hast Du weder **Tickets anzeigen** noch **Tickets erstellen**, siehst Du den Eintrag **Support** in der Seitenleiste nicht. Wie Rechte vergeben werden, erfährst Du unter [Rollen und Rechte im Team verwalten](/tutorials/general/teams/manage-roles-and-permissions).

## Ticket erstellen

1. **Formular öffnen**\
   Klicke in der linken Seitenleiste unter **Hilfe** auf **Ticket erstellen**. Alternativ öffnest Du **Support** und klickst dort auf **Ticket erstellen**.

2. **Kategorie wählen**\
   Wähle unter **Wähle eine Kategorie** das Thema, das am besten passt. Zu jeder Kategorie zeigt das Formular eine kurze Beschreibung.

   ![Ticket-Formular mit der Auswahl „Wähle eine Kategorie“, markierter Kategorie „Technisches Problem“ und ihrer Beschreibung darunter](images/02-kategorie-waehlen.webp)

3. **Produkt verknüpfen (falls angeboten)**\
   Wähle unter **Wähle ein Produkt** den Server oder die Domain, um die es geht. So sehen wir sofort, welchen Dienst Du meinst. Welche Produkte Du wählen kannst, hängt von der Kategorie ab, siehe Tabelle unten. Gesperrte Dienste sind mit **Gesperrt** markiert.

   ![Ticket-Formular mit geöffneter Auswahl „Wähle ein Produkt“, Suche „Web“ und dem markierten Rootserver Webserver in der Liste](images/03-produkt-verknuepfen.webp)

4. **Zahlung verknüpfen (nur Buchhaltung)**\
   In der Kategorie für Rechnungen und Zahlungen kannst Du unter **Wähle eine Transaktion** zusätzlich eine Zahlung oder Spende auswählen. Insgesamt hängst Du höchstens 10 Verknüpfungen an ein Ticket.

5. **Betreff eintragen**\
   Fasse Dein Anliegen unter **Betreff** in wenigen Worten zusammen (bis 255 Zeichen). Passen Anleitungen zu Deinem Betreff, zeigt das Formular sie unter **Vielleicht hilft Dir das schon weiter** an.

6. **Nachricht schreiben**\
   Beschreibe unter **Nachricht** Dein Anliegen so genau wie möglich.

7. **Dateien anhängen (optional)**\
   Klicke unten links im Formular auf den runden Plus-Button (**+**) oder ziehe Dateien direkt auf das Formular.

8. **Ticket absenden**\
   Klicke auf **Ticket absenden**.

   ![Unterer Rand des Ticket-Formulars mit dem runden Plus-Button zum Anhängen von Dateien (1) und dem Button „Ticket absenden“ (2)](images/07-dateien-anhaengen-und-absenden.webp)

Diese Kategorien stehen Dir zur Auswahl:

| Kategorie | Wofür | Verknüpfbar |
| --- | --- | --- |
| Allgemeine Anfrage | Alles, was in keine andere Kategorie passt, z.B. Fragen zu Deinem Team | Server und Domains |
| Technisches Problem | Dein Gameserver, Rootserver oder TeamSpeak läuft nicht wie er soll | Server |
| Domains | Umzug, Auth-Code oder ein DNS-Eintrag, der nicht greift | Domains |
| Bestellung | Etwas Neues buchen oder Dein Produkt aufrüsten | Server und Domains |
| Buchhaltung | Rechnungen, Zahlungen und Guthaben | Server, Domains, Zahlungen und Spenden |
| Account | Zwei-Faktor-Anmeldung, E-Mail-Adresse ändern oder Konto löschen | nichts |

> [!TIP]
> **So helfen wir Dir am schnellsten**\
> Nenne in Deiner Nachricht, was Du getan hast, was passiert ist und was Du stattdessen erwartet hast. Kopiere Fehlermeldungen wörtlich hinein und hänge bei Serverproblemen einen Screenshot oder die Logdatei an.

### Erlaubte Dateien

Jede Datei darf bis zu 20 MB groß sein. Diese Formate kannst Du anhängen:

| Art | Dateiendungen |
| --- | --- |
| Logs und Konfigurationen | `.log`, `.txt`, `.json`, `.yml`, `.yaml`, `.cfg`, `.ini`, `.properties` |
| Bilder | `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif` |
| Dokumente und Videos | `.pdf`, `.mp4` |

Andere Formate lehnt das Formular mit dem Hinweis **Nicht unterstützter Dateityp** ab. Packe Dateien deshalb nicht in ein Archiv, sondern hänge sie einzeln an.

> [!WARNING]
> Hänge keine Passwörter, Zugangsdaten oder privaten Schlüssel an und schreibe sie auch nicht in die Nachricht.

## Ticket für Dein Team freigeben

Mit dem Schalter **Für mein Team sichtbar** teilst Du ein Ticket mit Deinem aktuellen Team. Mitglieder mit dem Recht **Tickets anzeigen** können es dann lesen, mit **Antworten & schließen** auch antworten. Benachrichtigungen bekommst weiterhin nur Du.

Den Schalter findest Du beim Erstellen im Formular und später in den Details des Tickets: Klicke dort oben rechts auf das Symbol mit den Schiebereglern, dann öffnen sich die **Einstellungen** mit dem Schalter. Ein- und ausschalten kann ihn nur, wer das Ticket erstellt hat. Schließen und erneut öffnen bleibt ebenfalls bei Dir.

![Details eines Tickets mit dem Symbol mit den Schiebereglern (1), darunter die geöffneten „Einstellungen“ mit dem Schalter „Für mein Team sichtbar“ (2)](images/01-fuer-mein-team-sichtbar.webp)

> [!IMPORTANT]
> Zahlungen und Spenden gehören Dir persönlich. Gibst Du ein Ticket frei, an dem Zahlungen hängen, sehen Deine Teammitglieder Betrag, Art und Datum dieser Buchungen.

## Tickets ansehen und antworten

1. **Support öffnen**\
   Klicke in der linken Seitenleiste unter **Hilfe** auf **Support**. Eine Zahl am Eintrag zeigt Dir, wie viele Tickets auf Deine Antwort warten.

2. **Ticket finden**\
   Filtere die Liste über **Offen**, **Geschlossen** und **Alle**. Weitere Filter blendest Du über das Symbol mit den Schiebereglern neben dem Suchfeld ein (**Filter ein- und ausblenden**): Mit **Wartet auf Deine Antwort** siehst Du nur Tickets, bei denen wir auf Dich warten. Zusätzlich kannst Du nach Kategorie (**Alle Abteilungen**) und nach Dienst (**Alle Server und Domains**) filtern.

   ![Ticket-Liste mit den Filtern „Offen“, „Geschlossen“ und „Alle“ (1), dem eingeblendeten Filterbereich mit „Alle Abteilungen“ und „Alle Server und Domains“ und dem Filter „Wartet auf Deine Antwort“ (2)](images/02-ticket-finden.webp)

3. **Antwort schreiben**\
   Öffne das Ticket, schreibe Deine Nachricht in das Antwortfeld unter dem Verlauf und hänge bei Bedarf über den runden Plus-Button (**+**) weitere Dateien an.

4. **Antwort senden**\
   Klicke auf **Antwort senden**.

   ![Antwortfeld unter einem Ticket mit einer geschriebenen Antwort, dem runden Plus-Button zum Anhängen von Dateien (1) und dem Button „Antwort senden“ (2)](images/03-antwort-schreiben.webp)

Haben wir Dir geantwortet, erscheint auf der Startseite des Dashboards außerdem ein Hinweis mit **Zum Ticket**. Siehst Du bei einem geteilten Ticket den Hinweis „Du kannst dieses Ticket lesen, aber nicht darauf antworten.“, fehlt Dir das Recht **Antworten & schließen**.

### Ticket-Status

| Status | Bedeutung |
| --- | --- |
| **Neu** | Dein Ticket ist angekommen und wartet auf die erste Antwort. |
| **In Bearbeitung** | Wir kümmern uns um Dein Anliegen. |
| **Neue Supportantwort** | Wir haben geantwortet und warten auf Deine Rückmeldung. |
| **Wartend** | Wir warten auf eine Rückmeldung von außerhalb. Du musst nichts tun. |
| **Geschlossen** | Das Ticket ist abgeschlossen. |

## Ticket schließen oder erneut öffnen

Ist Dein Anliegen gelöst, schließt Du das Ticket in seinen Details mit **Ticket schließen**. Brauchst Du doch noch Hilfe, öffnest Du es dort mit **Ticket erneut öffnen** wieder. In einem geschlossenen Ticket kannst Du erst wieder antworten, wenn Du es erneut geöffnet hast.

![Details eines Tickets mit dem markierten Button „Ticket schließen“](images/01-ticket-schliessen.webp)

Schließen und erneut öffnen kann nur, wer das Ticket erstellt hat und das Recht **Antworten & schließen** besitzt.

### Automatisch geschlossene Tickets

Steht ein Ticket auf **Neue Supportantwort**, warten wir auf Deine Rückmeldung. Kommt innerhalb einer bestimmten Zeit keine Reaktion mehr, schließen wir das Ticket automatisch. Daran erkennst Du es:

- Im Verlauf des Tickets steht eine Systemnachricht: „Dieses Ticket wurde automatisch geschlossen, weil seit … Tagen keine Rückmeldung mehr kam.“ Die Nachricht nennt die genaue Anzahl der Tage.
- In der Glocke erscheint die Benachrichtigung **Ticket automatisch geschlossen**, sofern Du sie in Deinen Benachrichtigungseinstellungen nicht abgeschaltet hast. Eine E-Mail schicken wir dafür nicht.

Ist Dein Anliegen noch nicht gelöst, öffne das Ticket mit **Ticket erneut öffnen** wieder und antworte darin, oder erstelle ein neues Ticket. Tickets mit einem anderen Status, z.B. **Neu** oder **In Bearbeitung**, schließen sich nicht automatisch.

## Support-Sitzung in Deinem Konto

Manchmal arbeitet unser Support direkt in Deinem Konto und sperrt dafür einzelne oder alle Server, damit sich nichts überschneidet. Solange eine solche Sperre besteht, zeigt das Dashboard oben einen Hinweis **Support-Sitzung aktiv** mit dem Text „Unser Support arbeitet gerade an Deinem Account“. Ein Badge daneben zeigt, was gesperrt ist:

| Badge | Bedeutung |
| --- | --- |
| **1 Server gesperrt** oder z.B. **3 Server gesperrt** | Diese Server kannst Du während der Sitzung nicht ändern. Alles andere funktioniert normal. |
| **Alle Server gesperrt** | Du kannst während der Sitzung keine Änderungen vornehmen. |

Ansehen kannst Du Deine Server auch während einer Sperre. Läuft die Sitzung nur für eine begrenzte Zeit, zeigt der Hinweis daneben die verbleibende Zeit. Endet die Sitzung, erscheint die Meldung **Support-Sitzung beendet** mit dem Text „Alle Einschränkungen wurden aufgehoben“. Alle Sperren enden mit der Sitzung.

## Weitere Hilfe

Im Bereich **Support** und im Ticket-Formular findest Du über **Weitere Hilfe** Links zu den **Anleitungen**, zur **Status Seite** und zum **Community Discord**. Auf der [Statusseite](https://status.emeraldhost.de/) siehst Du, ob gerade eine Störung oder Wartung läuft. Das lohnt sich vor einem Ticket, wenn Dein Server plötzlich nicht erreichbar ist.

> [!TIP]
> Viele Fragen beantworten unsere Anleitungen schon, z.B. [Team erstellen, wechseln und Mitglieder einladen](/tutorials/general/teams/create-and-switch-teams).
