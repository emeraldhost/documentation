---
slug: "domain-verlaengern"
language: "de"
title: "So verlängerst Du Deine Domain oder lässt sie auslaufen"
description: "Eine Domain manuell verlängern, die automatische Verlängerung einrichten oder die Domain bewusst auslaufen lassen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Domain verlängern"
sort: 11
related: ["domains/restore-expired-domain", "domains/understand-domain-status", "general/billing/manage-payment-methods", "general/billing/top-up-balance"]
---

Eine Domain läuft immer für eine feste **Laufzeit** von einem oder mehreren Jahren. Damit sie Dir erhalten bleibt, verlängerst Du sie rechtzeitig, entweder selbst über **Verlängern** oder automatisch mit der **Automatischen Verlängerung**. Möchtest Du eine Domain nicht mehr behalten, lässt Du sie auslaufen.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 0:29](https://www.youtube.com/watch?v=vB7jXxc9GpE&t=29s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=vB7jXxc9GpE

## Voraussetzungen

- Verlängern und die automatische Verlängerung einrichten kann nur der Team-Inhaber. Dafür steht die Berechtigung **Server & Domains verlängern**, die nur der Inhaber des Teams hat.
- Die Domain muss aktiv sein. Ist sie bereits abgelaufen, hilft Dir die Anleitung [Abgelaufene Domain wiederherstellen](/tutorials/domains/restore-expired-domain).

## Ablaufdatum prüfen

![Box „Domain Informationen“ einer bald ablaufenden Domain mit dem Hinweis „Deine Domain läuft bald ab!“ (1) und dem Ablaufdatum unter „Läuft ab“ (2)](images/01-ablaufdatum-pruefen.webp)

Öffne im Dashboard den Tab **Domain** und klicke auf Deine Domain. In der **Übersicht** zeigt die Box **Domain Informationen** unter **Läuft ab**, wann Deine Domain abläuft. Läuft die Domain bald ab, erscheint dort zusätzlich der Hinweis „Deine Domain läuft bald ab!“.

Vor dem Ablaufdatum erinnern wir Dich außerdem per E-Mail, das erste Mal 90 Tage vorher.

## Domain manuell verlängern

Eine manuelle Verlängerung ist erst innerhalb der letzten 90 Tage vor dem Ablaufdatum möglich. Vorher ist der Button **Verlängern** ausgegraut und ein Tooltip nennt Dir das Verlängerungsfenster.

1. **Verlängerung öffnen**\
   Klicke oben in der Verwaltung auf **Verlängern**. Alternativ wählst Du im Dropdown **Aktionen** den Eintrag **Verlängern**, klickst in der Box **Domain Informationen** auf das Datum unter **Läuft ab** oder wählst in der Domainliste im Menü der Zeile **Verlängern**.

2. **Zeitraum wählen**\
   Wähle im Schritt **Laufzeit**, um wie viele Jahre Du Deine Domain verlängern möchtest. Welche Zeiträume möglich sind, hängt von der Domainendung ab.

   ![Dialog „emerald.game verlängern“ im Schritt „Laufzeit“ mit markierter Auswahl von 1 bis 10 Jahren und dem Gesamtbetrag darunter](images/02-laufzeit-waehlen.webp)

3. **Zahlungsmethode wählen**\
   Wähle im Schritt **Zahlungsmethode**, wie Du bezahlen möchtest.

4. **Zusammenfassung prüfen**\
   Der Schritt **Zusammenfassung** zeigt Dir das aktuelle und das neue Ablaufdatum sowie den Preis. Prüfe die Angaben und schließe die Verlängerung ab.

Die manuelle Verlängerung ist eine einmalige Zahlung und schaltet keine automatische Verlängerung ein. Pro Domain kann immer nur eine Verlängerung gleichzeitig in Bearbeitung sein.

## Automatische Verlängerung einrichten

Mit der automatischen Verlängerung verlängern wir Deine Domain selbstständig vor dem Ablauf. Dafür hinterlegst Du eine Zahlungsmethode, die wir sicher bei unserem Zahlungsdienstleister speichern und kurz vor Ablauf belasten.

1. **Dialog öffnen**\
   Klicke in der Box **Domain Informationen** auf die Zeile **Automatische Verlängerung**. Steht sie auf **Inaktiv**, wird Deine Domain nicht automatisch verlängert. Es öffnet sich der Dialog **Automatische Verlängerung**.

   ![Box „Domain Informationen“ mit markierter Zeile „Automatische Verlängerung“ im Zustand „Inaktiv“](images/03-automatische-verlaengerung.webp)

2. **Zahlungsmethode wählen**\
   Wähle im Schritt **Zahlungsmethode** eine gespeicherte Zahlungsmethode. Hast Du noch keine, klicke auf **Neue Zahlungsmethode hinzufügen** und folge der Einrichtung über **Weiter zur Einrichtung**.

   ![Dialog „Automatische Verlängerung“ für emerald.game im Schritt „Zahlungsmethode“ mit der markierten gespeicherten Kreditkarte (1) und dem Button „Weiter“ (2)](images/04-auto-zahlungsmethode.webp)

3. **Übersicht prüfen**\
   Im Schritt **Übersicht** siehst Du, um wie viele Jahre jeweils verlängert wird, in welchem Zeitraum die Abbuchung erfolgt und den **Betrag pro Verlängerung**.

   ![Dialog „Automatische Verlängerung“ im Schritt „Übersicht“ mit der Verlängerung um 1 Jahr, dem Abbuchungszeitraum, dem markierten „Betrag pro Verlängerung“ (1) und dem Button „Aktivieren“ (2)](images/05-auto-uebersicht.webp)

4. **Aktivieren**\
   Klicke auf **Aktivieren**. Die Zeile zeigt danach **Aktiv**.

Die automatische Verlängerung startet 30 Tage vor dem Ablaufdatum. Schlägt die Zahlung fehl, versuchen wir es bis zu drei Mal. Klappt es auch dann nicht, schalten wir die automatische Verlängerung aus und Du bekommst eine Benachrichtigung, dass Deine Domain nicht automatisch verlängert werden konnte. Verlängere sie in diesem Fall rechtzeitig selbst.

> [!NOTE]
> Wie Du Zahlungsmethoden hinzufügst oder entfernst, erfährst Du unter [Zahlungsmethoden verwalten](/tutorials/general/billing/manage-payment-methods).

### Automatische Verlängerung ausschalten

Öffne den Dialog **Automatische Verlängerung** erneut und klicke unten auf **Automatische Verlängerung deaktivieren**. Im selben Dialog kannst Du auch die Zahlungsmethode wechseln und mit **Änderungen speichern** übernehmen.

## Domain auslaufen lassen

Einen eigenen Button zum Kündigen gibt es nicht. Möchtest Du eine Domain nicht behalten, schaltest Du die automatische Verlängerung aus und verlängerst sie nicht.

Ist eine Domain drei Tage vor dem Ablaufdatum nicht verlängert und die automatische Verlängerung ausgeschaltet, veranlassen wir die Löschung bei der Registry. Bis zum Tag vor dem Ablaufdatum kannst Du sie trotzdem noch verlängern. Ab dem Ablauftag ist das nicht mehr möglich, die Verwaltung zeigt dann den Hinweis **Verlängerung nicht mehr möglich**.

> [!WARNING]
> Nach dem Ablauf kannst Du an der Domain nichts mehr ändern, auch keine DNS-Einträge oder Nameserver. Zurück bekommst Du sie nur noch über eine kostenpflichtige Wiederherstellung, solange die Frist dafür läuft. Danach wird sie endgültig gelöscht.

> [!TIP]
> Ist Deine Domain schon abgelaufen, lies weiter unter [Abgelaufene Domain wiederherstellen](/tutorials/domains/restore-expired-domain). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
