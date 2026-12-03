---
slug: "domain-status-verstehen"
language: "de"
title: "So liest Du die Übersicht und den Status Deiner Domain"
description: "Domainliste, Verwaltung und Übersicht Deiner Domain verstehen und wissen, was jeder Status bedeutet und was Du dann tun kannst"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Domain-Status verstehen"
sort: 3
related: ["domains/register-domain", "domains/renew-domain", "domains/restore-expired-domain", "domains/manage-dns-records"]
---

In der **Verwaltung** Deiner Domain siehst Du auf einen Blick, in welchem Zustand sie ist, wann sie abläuft und was Du gerade mit ihr tun kannst. Dieser Zustand heißt **Status**. Diese Anleitung zeigt Dir, wo Du welche Angabe findest und was jeder Status bedeutet.

## Deine Domains im Dashboard

![Domainliste im Dashboard mit den Spalten Domain, Läuft ab und Status und geöffnetem Menü einer Zeile mit markiertem Eintrag „Anzeigen“](images/01-domainliste.webp)

Öffne das Dashboard und wähle oben den Reiter **Domain**. Die Liste zeigt alle Domains des Teams, in dem Du gerade arbeitest:

| Spalte | Bedeutung |
| --- | --- |
| **Domain** | Der Name Deiner Domain. |
| **Läuft ab** | Wann die gebuchte Laufzeit endet. Ist eine Domain abgelaufen und noch wiederherstellbar, steht hier zusätzlich, wie lange das noch geht, z.B. „Wiederherstellbar noch 20 Tage“. |
| **Status** | Der aktuelle Status, z.B. **Aktiv**. Daneben kann ein Hinweis wie **Bestätigung nötig** oder **Abgeschaltet** stehen, wenn der Inhaber der Domain bestätigt werden muss. |

Über das Menü (**…**) am Ende einer Zeile kommst Du mit **Anzeigen** zur Verwaltung der Domain. Je nach Status findest Du dort auch **Verlängern** oder **Wiederherstellen**.

> [!NOTE]
> Domains mit dem Status **Löschung geplant**, **Gelöscht**, **Quarantäne** oder **Wegtransferiert** verschwinden aus der Liste. Abgelaufene Domains bleiben sichtbar, solange Du sie noch wiederherstellen kannst.

## Verwaltung öffnen

1. **Domain auswählen**\
   Klicke in der Liste auf Deine Domain. Es öffnet sich die Verwaltung mit der Seite **Übersicht**.

2. **Bereich wählen**\
   In der linken Seitenleiste findest Du unter **Verwaltung** die Bereiche **Übersicht**, **DNS-Einträge** und **Weiterleitungen**. Ist ein Eintrag ausgegraut, fehlt Dir das passende Recht oder die Domain lässt gerade keine Änderungen zu (siehe [Nur lesen](#nur-lesen)).

   ![Seitenleiste der Domainverwaltung mit den markierten Bereichen Übersicht, DNS-Einträge und Weiterleitungen (1) und der Karte mit dem Domainnamen für „Domain wechseln“ (2)](images/02-seitenleiste.webp)

3. **Andere Domain öffnen (optional)**\
   Über die Karte mit dem Domainnamen oben in der Seitenleiste öffnest Du **Domain wechseln** und springst direkt zu einer anderen Domain.

## Die Kopfzeile

![Kopfzeile der Domainverwaltung mit der Status-Anzeige „AKTIV“ (1), der Domain-ID (2) und dem Button „Verlängern“ (3)](images/03-kopfzeile.webp)

Ganz oben auf jeder Seite der Verwaltung steht eine Leiste mit diesen Angaben:

- **Status-Anzeige**\
  **AKTIV** in Grün, **ABGELAUFEN** in Rot oder **GESPERRT** in Rot, wenn wir die Domain gesperrt haben.

- **Domain-ID**\
  Die Nummer Deiner Domain, z.B. `#123456`. Ein Klick kopiert sie. Gib sie an, wenn Du ein Support-Ticket schreibst.

- **Verlängern** oder **Wiederherstellen**\
  Mit **Verlängern** verlängerst Du die Laufzeit. Der Button ist nur in einem Zeitraum vor dem Ablaufdatum aktiv; fährst Du mit der Maus darüber, zeigt Dir ein Hinweis, ab wann. Ist die Domain abgelaufen und wiederherstellbar, steht hier stattdessen **Wiederherstellen**.

Rechts neben dem Domainnamen öffnest Du das Dropdown **Aktionen**:

| Aktion | Wofür |
| --- | --- |
| **Verlängern** / **Wiederherstellen** | Wie der Button in der Kopfzeile. Siehe [Domain verlängern](/tutorials/domains/renew-domain) und [Abgelaufene Domain wiederherstellen](/tutorials/domains/restore-expired-domain). |
| **DNS verwalten** | Öffnet die Seite **DNS-Einträge**. Siehe [DNS-Einträge verwalten](/tutorials/domains/manage-dns-records). |
| **Weiterleitungen** | Öffnet die Seite **Weiterleitungen**. Siehe [Weiterleitungen einrichten](/tutorials/domains/set-up-redirects). |
| **Nameserver bearbeiten** | Eigene Nameserver eintragen. Siehe [Nameserver ändern und DNSSEC einrichten](/tutorials/domains/change-nameservers-and-dnssec). |
| **Domain übertragen** | Die Domain an ein anderes Team oder einen anderen Nutzer abgeben. Siehe [Domain an ein anderes Team übertragen](/tutorials/domains/transfer-domain-to-another-team). |

![Geöffnetes Dropdown „Aktionen“ der Domainverwaltung (1) mit Verlängern, DNS verwalten, Weiterleitungen, Nameserver bearbeiten und Domain übertragen](images/04-aktionen-menue.webp)

## Die Übersicht

### Domain Informationen

![Box „Domain Informationen“ mit markiertem Status „Aktiv“ (1), darunter Domain, Registriert und Läuft ab, und der Zeile „Automatische Verlängerung“ im Zustand „Aktiv“ mit der hinterlegten Kreditkarte (2)](images/05-domain-informationen.webp)

Die Box **Domain Informationen** zeigt:

| Zeile | Bedeutung |
| --- | --- |
| **Status** | Der genaue Status Deiner Domain (siehe Tabelle unten). |
| **Domain** | Der Domainname. Ein Klick kopiert ihn. |
| **Registriert** | Seit wann die Domain registriert ist. Fährst Du mit der Maus darüber, siehst Du das genaue Datum. |
| **Läuft ab** | Wann die Laufzeit endet. Ist die Domain abgelaufen, steht der Wert in Rot. |
| **Automatische Verlängerung** | Ob die Domain automatisch verlängert wird: **Aktiv** oder **Inaktiv**. |

Läuft Deine Domain bald ab, erscheint darüber der Hinweis „Deine Domain läuft bald ab! Verlängere sie rechtzeitig, um den Zugriff nicht zu verlieren.“ Ist sie schon abgelaufen und noch wiederherstellbar, steht dort „Deine Domain ist abgelaufen.“ mit der verbleibenden Frist.

### Weitere Boxen

- **Domain-Kontakte**\
  Die Kontaktdaten, die als Inhaber und Admin der Domain eingetragen sind. Die Daten sieht nur der Team-Inhaber, alle anderen sehen hier einen Hinweis. Siehe [Domain-Kontakte verwalten](/tutorials/domains/manage-domain-contacts).

- **Nameserver**\
  Welche Nameserver Deine Domain nutzt. Steht dort **Standard-Nameserver aktiv**, nutzt sie unsere Nameserver und die DNS-Einträge aus Deiner Verwaltung gelten. Darunter steht die Zeile **DNSSEC**.

- **Transfer**\
  Hier holst Du den Auth-Code, wenn Du die Domain zu einem anderen Anbieter umziehen willst, und siehst den Stand der **Transfer-Sperre**. Siehe [Domain zu einem anderen Anbieter umziehen](/tutorials/domains/transfer-domain-away).

### Hinweise über der Übersicht

Unter dem Domainnamen können Hinweise erscheinen, die Du nicht übersehen solltest:

- **Inhaberdaten hinterlegen**: Für die Domain sind noch keine Inhaberdaten hinterlegt. Erst wenn Du sie hinterlegst, kannst Du die Domain verwalten. Das kann nur der Team-Inhaber.
- **Bestätigung des Domaininhabers erforderlich**: Der Inhaber muss seine E-Mail-Adresse bis zu einer Frist bestätigen, sonst wird die Domain abgeschaltet. Siehe [NIS2-Inhaberverifizierung](/tutorials/domains/nis2-domain-verification).
- **Deine Domain ist gesperrt**: Wir haben die Domain gesperrt. Über **Support kontaktieren** erfährst Du mehr.
- **Transfer ausstehend**: Du hast die Domain an einen anderen Nutzer übergeben, der noch nicht angenommen hat. Mit **Transfer abbrechen** ziehst Du die Übergabe zurück. Siehe [Domain an ein anderes Team übertragen](/tutorials/domains/transfer-domain-to-another-team).

## Alle Status im Überblick

| Status | Bedeutung | Was Du tun kannst |
| --- | --- | --- |
| **Aktiv** | Die Domain läuft und gehört Dir. | Alles: DNS, Weiterleitungen, Nameserver, Verlängern, Übertragen. |
| **Registriert** | Die Domain ist registriert und läuft. | Wie bei **Aktiv**. |
| **Registrierung läuft** | Wir haben die Domain bei der Vergabestelle beantragt. | Warten, bis sie aktiv ist. Kontakte lassen sich noch nicht ändern. |
| **Registrierung fehlgeschlagen** | Die Vergabestelle hat die Registrierung abgelehnt. | Nichts mehr: Die Bestellung ist gescheitert, der Betrag liegt wieder in Deinem Guthaben. Die Domain verschwindet aus der Liste. |
| **Transfer läuft** | Die Domain zieht gerade zu uns um. | Warten, bis sie aktiv ist. Kontakte lassen sich noch nicht ändern. |
| **Transfer fehlgeschlagen** | Der Umzug zu uns hat nicht geklappt. | Nichts mehr: Die Bestellung ist gescheitert, der Betrag liegt wieder in Deinem Guthaben. Die Domain verschwindet aus der Liste. |
| **Abgelaufen** | Die Laufzeit ist zu Ende. | Nur lesen. |
| **Wiederherstellung möglich** | Die Domain ist abgelaufen, lässt sich aber noch zurückholen. | Nur **Wiederherstellen**, bevor die Frist endet. |
| **Gesperrt** | Die Domain ist gesperrt. | Nur lesen und den Support kontaktieren. |
| **Löschung geplant** | Die Domain wird gelöscht. | Nur lesen. |
| **Gelöscht** | Die Domain ist gelöscht. | Nur lesen. |
| **Quarantäne** | Die Domain ist gelöscht und befindet sich in Quarantäne. | Nur lesen. |
| **Wegtransferiert** | Die Domain liegt jetzt bei einem anderen Anbieter. | Die Verwaltung lässt sich nicht mehr öffnen. |

<a name="nur-lesen"></a>

### Nur lesen

„Nur lesen“ heißt: Du siehst die Domain, kannst aber nichts ändern. **DNS-Einträge** und **Weiterleitungen** sind in der Seitenleiste ausgegraut, und auch Nameserver, Kontakte, Verlängern und das Abrufen des Auth-Codes gehen nicht. Versuchst Du es trotzdem, erscheint die Meldung „Diese Domain ist abgelaufen oder in Wiederherstellung. Änderungen sind derzeit nicht möglich.“

Bei einer gesperrten Domain bleiben alle Seiten lesbar, jede Änderung wird aber abgelehnt, bis die Sperre aufgehoben ist.

> [!WARNING]
> Endet die Frist zum Wiederherstellen, wird die Domain endgültig gelöscht. Wie Du eine abgelaufene Domain rechtzeitig zurückholst, erfährst Du unter [Abgelaufene Domain wiederherstellen](/tutorials/domains/restore-expired-domain).

## Teamrechte

Was ein Teammitglied in der Verwaltung einer Domain darf, legt seine Rolle fest:

| Recht | Erlaubt |
| --- | --- |
| **Domain öffnen** | Die Verwaltung der Domain öffnen. |
| **DNS-Einträge** | DNS-Einträge anlegen, ändern, löschen und Server verbinden. |
| **Weiterleitungen** | Weiterleitungen anlegen, ändern und löschen. |
| **Nameserver** | Nameserver und DNSSEC ändern. |
| **Auth-Code für Anbieterwechsel abrufen** | Den Auth-Code abrufen. Nur für den Team-Inhaber. |
| **Domain übertragen** | Die Domain an ein anderes Team oder einen anderen Nutzer abgeben. Nur für den Team-Inhaber. |
| **Server & Domains verlängern** | Verlängern, automatische Verlängerung und Wiederherstellen. Nur für den Team-Inhaber. |

Wie Du Rollen anpasst, erfährst Du unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).

Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
