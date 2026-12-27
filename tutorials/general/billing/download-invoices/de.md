---
slug: "rechnungen-herunterladen"
language: "de"
title: "So lädst Du Rechnungen und Belege herunter"
description: "Transaktionen im Dashboard finden, Rechnungen und Belege ansehen oder als PDF herunterladen und die Rechnungsdaten richtig hinterlegen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Rechnungen herunterladen"
sort: 6
related: ["general/account/manage-profile-and-billing-details", "general/billing/top-up-balance", "general/billing/manage-payment-methods", "general/billing/cancel-and-refund"]
---

Alle Zahlungen, Bestellungen und Gutschriften Deines Kontos findest Du auf der Seite **Transaktionen**. Dort lädst Du Rechnungen und Belege als PDF herunter oder öffnest sie direkt im Browser. Eine Transaktion ist dabei jede Bewegung auf Deinem Konto, z.B. eine Zahlung, eine Bestellung oder eine Gutschrift.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 1:23](https://www.youtube.com/watch?v=f3zu7ysaIZY&t=83s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=f3zu7ysaIZY

> [!NOTE]
> Transaktionen gehören zu Deinem persönlichen Konto, nicht zu einem Team. Du siehst nur Deine eigenen Transaktionen, auch wenn Du für ein Team bestellt hast.

## Transaktionen öffnen

1. **Seite öffnen**\
   Klicke im Dashboard in der linken Seitenleiste auf **Rechnungen**. Es öffnet sich die Seite **Transaktionen**.

2. **Jahr wählen**\
   Die Liste zeigt immer ein ganzes Jahr, zu Beginn das aktuelle. Über die Jahresauswahl rechts über der Tabelle wechselst Du zu einem anderen Jahr, in dem es Transaktionen gibt.

   ![Seite „Transaktionen“ mit markierter Jahresauswahl (1) und dem Suchfeld (2) über der Tabelle mit den Spalten ID, Datum, Typ, Betrag und Status](images/02-transaktionen-jahr-und-suche.webp)

3. **Transaktion suchen**\
   Über das Suchfeld findest Du eine Transaktion nach ID, Datum, Typ, Betrag oder Status. Die Suche gilt für das gewählte Jahr.

Die Tabelle zeigt für jede Transaktion die Spalten **ID**, **Datum**, **Typ**, **Betrag** und **Status**.

## Rechnung oder Beleg herunterladen

1. **Menü öffnen**\
   Klicke in der Zeile der Transaktion rechts auf das Menü (**⋮**).

2. **Dokument wählen**\
   Wähle **Rechnung ansehen** oder **Beleg ansehen**, um das PDF in einem neuen Tab zu öffnen. Mit **Rechnung herunterladen** oder **Beleg herunterladen** speicherst Du es direkt.

   ![Zeile einer bezahlten Zahlung über 50,00 € mit geöffnetem Menü (⋮) und markiertem Eintrag „Rechnung ansehen“](images/05-rechnung-ansehen-oder-herunterladen.webp)

Die Dateien heißen `invoice-<ID>.pdf` für Rechnungen und `receipt-<ID>.pdf` für Belege, jeweils mit der ID der Transaktion.

| Dokument | Wann es angeboten wird |
| --- | --- |
| Rechnung | Sobald für die Transaktion eine Rechnung erstellt wurde. Rechnungen gibt es für eingegangene Zahlungen. |
| Beleg | Für jede bezahlte oder abgeschlossene Transaktion. Den **Transaktionsbeleg** erstellen wir bei jedem Abruf automatisch. |

Hat eine Transaktion weder Rechnung noch Beleg, z.B. weil sie noch **Offen** ist, gibt es in ihrer Zeile kein Menü.

> [!NOTE]
> Rechnungen erstellen wir automatisch, nachdem eine Zahlung bei uns eingegangen ist. Das kann einen Moment dauern. Taucht **Rechnung ansehen** direkt nach der Zahlung noch nicht auf, schau etwas später noch einmal nach.

## Rechnungsdaten hinterlegen

Auf Deinen Rechnungen stehen die Angaben aus Deinen **Rechnungsdaten**. Du findest sie über Dein Profilbild → **Konto** und dann in der Seitenleiste unter **Zahlungen** → **Rechnungsdaten**. Wie Du sie bearbeitest, erklärt [Profil und Rechnungsdaten verwalten](/tutorials/general/account/manage-profile-and-billing-details).

Für eine Zahlung über 250 € und bei manchen Zahlungsarten, z.B. Klarna oder Billie, muss die Rechnung Deinen vollständigen Namen und Deine Anschrift enthalten. Fehlen diese Angaben, bitten wir Dich vor dem Bezahlen mit dem Button **Zahlungsdaten vervollständigen** darum. Ohne die Angaben lässt sich eine solche Zahlung nicht starten.

> [!TIP]
> Trag Deine Rechnungsdaten am besten schon vor der ersten Bestellung vollständig ein. Dann musst Du beim Bezahlen nichts nachtragen.

## Transaktionstypen

| Typ | Bedeutung |
| --- | --- |
| **Zahlung** | Geld, das bei uns eingegangen ist, z.B. eine Aufladung oder die Zahlung einer Bestellung beim Zahlungsanbieter |
| **Bestellung** | Eine Bestellung, Verlängerung oder Änderung, die Du bezahlt hast |
| **Rückerstattung** | Eine Bestellung, die zurückerstattet wurde |
| **Zahlungsrückerstattung** | Eine Zahlung, die zurückerstattet wurde |
| **Gutschein** | Ein eingelöster Guthaben-Code aus einer Geschenkkarte |
| **Promotion** | Bonus-Guthaben, z.B. aus einem Aufladebonus |
| **Spende** | Eine gesendete oder erhaltene Spende |
| **Affiliate** | Eine Gutschrift aus dem Partnerprogramm |
| **Startguthaben** | Guthaben, das Du bei der Registrierung über einen Partner erhalten hast |
| **Guthaben (Admin)** / **Abbuchung (Admin)** | Eine Gutschrift oder Abbuchung durch unser Team |

Eine **Zahlung** mit dem Hinweis „Mandats-Verifizierung, als Guthaben gutgeschrieben“ ist der kleine Betrag, der beim Hinterlegen einer Zahlungsmethode abgebucht und Deinem Guthaben gutgeschrieben wurde.

## Status

| Status | Bedeutung |
| --- | --- |
| **Offen** | Die Zahlung wurde gestartet, aber noch nicht abgeschlossen. |
| **Ausstehend** | Die Zahlung oder Buchung wird noch verarbeitet. |
| **Autorisiert** | Die Zahlung ist beim Zahlungsanbieter freigegeben, aber noch nicht abgeschlossen. |
| **Bezahlt** | Die Zahlung ist eingegangen. |
| **Abgeschlossen** | Die Buchung ist erledigt, z.B. eine mit Guthaben bezahlte Bestellung. |
| **Abgebrochen** | Die Zahlung wurde abgebrochen. |
| **Abgelaufen** | Die Zahlung wurde nicht rechtzeitig abgeschlossen. |
| **Fehlgeschlagen** | Die Zahlung oder Buchung hat nicht geklappt. |
| **Rückerstattet** | Der Betrag wurde zurückerstattet. |

## Nächste Schritte

- [Profil und Rechnungsdaten verwalten](/tutorials/general/account/manage-profile-and-billing-details)
- [Guthaben aufladen](/tutorials/general/billing/top-up-balance)
- [Kündigung und Rückerstattung](/tutorials/general/billing/cancel-and-refund)

Fehlt eine Rechnung auch nach längerer Zeit, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
