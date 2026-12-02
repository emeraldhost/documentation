---
slug: "abgelaufene-domain-wiederherstellen"
language: "de"
title: "So stellst Du eine abgelaufene Domain wieder her"
description: "Eine abgelaufene Domain aus der Wiederherstellungsphase zurückholen, bevor sie endgültig gelöscht wird"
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
short_title: "Domain wiederherstellen"
sort: 12
related: ["domains/renew-domain", "domains/manage-domain-contacts", "domains/understand-domain-status", "general/billing/manage-payment-methods"]
---

Wird eine Domain nicht verlängert, kommt sie nach dem Ablauf in die **Wiederherstellungsphase** (auch Redemption-Phase genannt). In dieser Zeit kannst Du sie gegen eine Gebühr zurückholen. Läuft die Frist ab, wird die Domain endgültig gelöscht.

## Voraussetzungen

- Wiederherstellen kann nur der Team-Inhaber. Dafür steht die Berechtigung **Server & Domains verlängern**, die nur der Inhaber des Teams hat. Andere Teammitglieder sehen im Dialog einen entsprechenden Hinweis.
- Für die Domain müssen Inhaberdaten hinterlegt sein. Fehlen sie, siehst Du den Hinweis **Inhaberdaten hinterlegen**, siehe unten.

## Erkennen, ob Deine Domain wiederherstellbar ist

![Box „Domain Informationen“ einer abgelaufenen Domain mit dem markierten Hinweis „Deine Domain ist abgelaufen.“ und der verbleibenden Frist (1), darunter der Status „Wiederherstellung möglich“](images/01-wiederherstellung-moeglich.webp)

Öffne im Dashboard den Tab **Domain**. In der Domainliste steht bei einer wiederherstellbaren Domain „Wiederherstellbar noch …“ mit der verbleibenden Zeit. Klickst Du auf die Domain, siehst Du:

- in der Box **Domain Informationen** den Status **Wiederherstellung möglich**,
- den Hinweis „Deine Domain ist abgelaufen.“ mit der verbleibenden Zeit,
- oben in der Verwaltung den Button **Wiederherstellen**.

In dieser Phase ist die Domain schreibgeschützt: DNS-Einträge, Weiterleitungen, Nameserver und Kontakte lassen sich nicht ändern. Die einzige mögliche Aktion ist die Wiederherstellung.

> [!NOTE]
> Hat Deine Domain gerade ihren Ablauftag erreicht und war zur Löschung vorgemerkt, zeigt die Verwaltung zunächst den Hinweis **Verlängerung nicht mehr möglich**. Sobald die Domain bei der Registry gelöscht ist, kannst Du sie wiederherstellen.

## Domain wiederherstellen

1. **Wiederherstellung öffnen**\
   Klicke oben in der Verwaltung auf **Wiederherstellen**. Alternativ wählst Du den Eintrag im Dropdown **Aktionen** oder in der Domainliste im Menü der Zeile. Es öffnet sich der Dialog **Domain wiederherstellen** mit der Zeit, die Dir noch bleibt.

   ![Kopfzeile einer abgelaufenen Domain mit der Status-Anzeige „ABGELAUFEN“ und markiertem Button „Wiederherstellen“](images/02-wiederherstellen-button.webp)

2. **Preis abwarten**\
   Das Dashboard fragt den Preis beim Öffnen live bei der Registry ab. Währenddessen steht dort „Preis wird ermittelt …“.

3. **Zahlungsmethode wählen**\
   Wähle im Schritt **Zahlungsmethode**, wie Du bezahlen möchtest.

   ![Dialog „Domain wiederherstellen“ im Schritt „Zahlungsmethode“ mit der verbleibenden Frist, der gewählten gespeicherten Kreditkarte (1) und dem Betrag 26,22 € unter „Gesamt“ (2)](images/03-domain-wiederherstellen-dialog.webp)

4. **Übersicht prüfen**\
   Im Schritt **Übersicht** siehst Du **Abgelaufen am**, die **Frist zur Wiederherstellung**, Deine Zahlungsmethode und den Betrag unter **Gesamt**.

   ![Dialog „Domain wiederherstellen“ im Schritt „Übersicht“ mit Abgelaufen am und Frist zur Wiederherstellung (1), der Kreditkarte als Zahlungsmethode und dem Betrag unter „Gesamt“ (2)](images/04-uebersicht-pruefen.webp)

5. **Wiederherstellen**\
   Klicke auf **Wiederherstellen**.

Die Wiederherstellung holt Deine Domain aus der Wiederherstellungsphase zurück und verlängert sie. Es ist eine einmalige Zahlung ohne wiederkehrende Kosten.

> [!IMPORTANT]
> Was die Wiederherstellung kostet, siehst Du nur im Dialog. Der Preis hängt davon ab, in welcher Phase sich die Domain bei der Registry gerade befindet, und kann deshalb vom normalen Verlängerungspreis abweichen.

> [!CAUTION]
> Nach Ablauf der Frist wird die Domain endgültig gelöscht und kann nicht mehr zurückgeholt werden. Warte deshalb nicht bis zum letzten Tag.

## Inhaberdaten hinterlegen

Für manche Domains sind noch keine Inhaberdaten hinterlegt. Dann öffnet **Wiederherstellen** zuerst den Dialog **Inhaberdaten hinterlegen**. Wähle dort einen Deiner Domain-Kontakte oder lege einen neuen an und klicke auf **Inhaberdaten speichern**. Der Kontakt wird Inhaber und Admin der Domain und mit der Wiederherstellung beim Registrar eingetragen. Mehr dazu erfährst Du unter [Domain-Kontakte verwalten](/tutorials/domains/manage-domain-contacts).

## Wenn die Wiederherstellung nicht klappt

- **„Preis konnte nicht ermittelt werden“**\
  Die Registry ist gerade nicht erreichbar oder die Frist ist bereits abgelaufen. Ohne Preis lässt sich die Wiederherstellung nicht buchen. Versuche es in Kürze erneut.
- Es läuft bereits eine Bestellung\
  Meldet das Dashboard „Für diese Domain ist bereits eine Bestellung in Bearbeitung.“, läuft schon eine Wiederherstellung oder Verlängerung. Für eine Domain kann immer nur eine davon gleichzeitig laufen. Warte, bis die laufende Bestellung abgeschlossen ist.
- Kein gültiger Inhaber hinterlegt\
  Meldet das Dashboard, dass für die Domain kein gültiger Inhaber-Handle hinterlegt ist, wende Dich an den Support.

> [!TIP]
> Damit Dir das nicht noch einmal passiert, richte nach der Wiederherstellung die automatische Verlängerung ein, wie unter [Domain verlängern](/tutorials/domains/renew-domain) beschrieben. Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
