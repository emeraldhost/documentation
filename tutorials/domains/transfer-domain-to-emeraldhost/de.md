---
slug: "domain-zu-emeraldhost-umziehen"
language: "de"
title: "So ziehst Du Deine Domain zu EmeraldHost um"
description: "Eine Domain mit dem Auth-Code von Deinem bisherigen Anbieter zu EmeraldHost transferieren und den Status des Transfers verfolgen"
tags: []
date: "2026-12-01"
visibility: "public"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Domain umziehen"
sort: 2
related: ["domains/register-domain", "domains/understand-domain-status", "domains/manage-dns-records", "domains/transfer-domain-to-another-team"]
---

Liegt Deine Domain bei einem anderen Anbieter, kannst Du sie mit einem **Transfer** zu EmeraldHost umziehen. Dafür brauchst Du den **Autorisierungscode** (kurz Auth-Code), ein Passwort für Deine Domain, das Dir Dein bisheriger Anbieter gibt. Damit beweist Du, dass Du die Domain umziehen darfst.

## Voraussetzungen

- Ein Konto bei EmeraldHost, in dem Du angemeldet bist.
- Das Recht **Für das Team bestellen** in dem Team, in das die Domain umziehen soll. Dieses Recht ist dem Team-Inhaber vorbehalten.
- Der Auth-Code Deiner Domain von Deinem bisherigen Anbieter.

## Vor dem Transfer

- **Auth-Code besorgen**\
  Den Code bekommst Du bei Deinem bisherigen Anbieter. Wo genau, hängt von dessen Kundenbereich ab.

- **DNSSEC abschalten**\
  DNSSEC ist eine Signatur für die DNS-Antworten Deiner Domain. Ist es bei Deinem bisherigen Anbieter aktiv, schalte es dort vor dem Transfer ab. Die Domain kommt nach dem Umzug auf unsere Nameserver, und die signieren nicht.

- **DNS-Einträge notieren**\
  Schreib Dir die DNS-Einträge auf, die Deine Domain beim bisherigen Anbieter hat, z.B. für Deine Website oder Deine E-Mails. So kannst Du nach dem Umzug in Ruhe prüfen, ob alles Nötige bei uns eingetragen ist (siehe [DNS-Einträge verwalten](/tutorials/domains/manage-dns-records)).

> [!WARNING]
> Lässt Du DNSSEC beim alten Anbieter aktiv, kann Deine Domain nach dem Umzug zwischenzeitlich nicht aufgelöst werden: Website und E-Mails sind dann nicht erreichbar.

## Transfer starten

1. **Domain suchen**\
   Klicke auf unserer Website im Menü auf **Domains**, trag Deine Domain in das Suchfeld ein und klicke auf **Jetzt prüfen**.

2. **Transfer wählen**\
   Da Deine Domain schon registriert ist, steht beim Ergebnis **Bereits reserviert** mit der Frage „Ist dies Deine Domain?“. Klicke auf **Transferieren**. Es öffnet sich die Bestellseite: Oben steht Deine Domain, darunter „Domain transferieren“.

3. **Auth-Code eingeben**\
   Trag im Schritt **Autorisierungscode** den Code in das Feld **Gib den Domain-Autorisierungscode ein** ein. Achte darauf, ihn genau so zu übernehmen, wie Dein Anbieter ihn anzeigt.

   ![Schritt „Autorisierungscode“ der Bestellseite für emeraldhost.de mit dem eingetragenen Auth-Code (1) und dem Hinweis, DNSSEC vor dem Transfer beim bisherigen Anbieter abzuschalten](images/01-auth-code-eingeben.webp)

4. **Laufzeit wählen**\
   Wähle unter **Laufzeit**, für wie viele Jahre Du die Domain bei uns führst. Den Preis zu jeder Laufzeit siehst Du direkt in der Auswahl.

5. **Kontaktinformationen angeben**\
   Klicke auf **Kontaktinformationen angeben**. Der Button wird erst aktiv, wenn Du einen Auth-Code eingetragen hast. Lege fest, wer als Inhaber der Domain eingetragen wird: Wähle unter **Vorhandener Domain-Kontakt** einen bestehenden Kontakt oder **Neuen Domain-Kontakt anlegen**.

   ![„Bestellübersicht“ für emeraldhost.de mit 1 Jahr Laufzeit, dem Gesamtpreis und dem nach Eingabe des Auth-Codes aktiven Button „Kontaktinformationen angeben“ (1)](images/02-kontaktinformationen-angeben.webp)

   ![Schritt „Kontaktinformationen“ mit dem gewählten vorhandenen Domain-Kontakt Max Mustermann (1), darunter die daraus übernommenen Kontaktdaten mit Anschrift Musterstraße 1, 12345 Musterstadt und Telefonnummer](images/03-domain-kontakt-waehlen.webp)

6. **Zahlungsmethode wählen und bestellen**\
   Klicke auf **Zahlungsmethode auswählen**, wähle eine Zahlungsmethode oder Dein Guthaben und unter **Team** das Team für die Domain. Setze in der **Bestellübersicht** den Haken bei der Checkbox zum sofortigen Beginn der Ausführung und klicke auf **Kostenpflichtig bestellen**. Fehlen noch Rechnungsdaten, heißt der Button zuerst **Zahlungsdaten vervollständigen**. Trag sie im folgenden Dialog ein, danach erscheint **Kostenpflichtig bestellen**.

   ![„Bestellübersicht“ für den Transfer von emeraldhost.de mit gesetztem Haken bei der Bestätigung zum sofortigen Beginn der Ausführung (1) und dem Button „Kostenpflichtig bestellen“ (2)](images/04-bestellen.webp)

Die einzelnen Felder und die Zahlung funktionieren wie bei einer neuen Domain. Mehr dazu unter [Domain registrieren](/tutorials/domains/register-domain).

### Regeln für den Auth-Code

Der Code muss zwischen 6 und 255 Zeichen lang sein. Erlaubt sind Buchstaben, Ziffern und Sonderzeichen wie `+`, `/`, `=` oder `#`, aber keine Leerzeichen. Kopierst Du den Code, achte darauf, dass kein Leerzeichen am Anfang oder Ende mitkommt.

### Domain liegt schon bei EmeraldHost in einem anderen Team

Gehört die Domain bereits einem anderen Team bei EmeraldHost, funktioniert der Transfer nur mit dem Code, den der aktuelle Inhaber in seinem Dashboard abruft. Passt der Code nicht, erscheint die Meldung „Dieser Autorisierungscode passt nicht zu emerald.game. Bitte den aktuellen Inhaber, den Code in seinem Dashboard neu abzurufen, und gib den neuen Code hier ein.“

> [!TIP]
> Willst Du eine Domain nur zwischen Deinen eigenen Teams verschieben oder an einen anderen Nutzer bei uns abgeben, brauchst Du keinen Transfer mit Auth-Code. Dafür gibt es die Funktion **Domain übertragen**, siehe [Domain an ein anderes Team übertragen](/tutorials/domains/transfer-domain-to-another-team).

## Nach der Bestellung

1. **Transfer läuft**\
   Sobald die Bestellung bezahlt ist, starten wir den Transfer bei der Vergabestelle. Im Dashboard findest Du die Domain unter dem Reiter **Domain** mit dem Status **Transfer läuft**. Wie lange es dauert, entscheiden die Vergabestelle und Dein bisheriger Anbieter.

2. **Domain ist aktiv**\
   Ist der Transfer abgeschlossen, wechselt der Status auf **Aktiv**. Ab jetzt verwaltest Du die Domain bei uns.

3. **Falls der Transfer scheitert**\
   Wird der Transfer abgelehnt, schlägt die Bestellung fehl. Die Domain verschwindet dann aus Deiner Liste, und den vollen Betrag schreiben wir Deinem Guthaben gut. Prüfe anschließend den Code bei Deinem bisherigen Anbieter und starte den Transfer neu.

> [!IMPORTANT]
> Nach dem Umzug nutzt Deine Domain unsere Nameserver. Prüfe direkt danach unter **DNS-Einträge**, ob alle Einträge für Deine Website, Deine E-Mails und Deine Server vorhanden sind, und lege fehlende an.

## Nächste Schritte

- [Domain-Übersicht und Status verstehen](/tutorials/domains/understand-domain-status)
- [DNS-Einträge verwalten](/tutorials/domains/manage-dns-records)
- [Server mit Deiner Domain verbinden](/tutorials/domains/connect-server-to-domain)

Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
