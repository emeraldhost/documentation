---
slug: "dashboard-kennenlernen"
language: "de"
title: "So findest Du Dich im EmeraldHost Dashboard zurecht"
description: "Startseite, Produktliste, Schnellaktionen, Seitenleiste und Team-Auswahl des EmeraldHost Dashboards im Überblick"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Dashboard kennenlernen"
sort: 2
related: ["general/account/manage-profile-and-billing-details", "general/account/manage-notifications", "general/teams/create-and-switch-teams", "general/billing/renew-services"]
---

Das **Dashboard** ist Dein Kundenbereich bei EmeraldHost. Hier siehst Du alle Gameserver, Rootserver, TeamSpeak Server und Domains Deines Teams, öffnest ihre Verwaltung und erreichst Konto, Rechnungen und Support. Diese Anleitung zeigt Dir, wo Du was findest.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 0:30](https://www.youtube.com/watch?v=f3zu7ysaIZY&t=30s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=f3zu7ysaIZY

> [!NOTE]
> Das Dashboard kannst Du erst nutzen, wenn Du Deine E-Mail-Adresse bestätigt hast. Wie das geht, erfährst Du unter [Konto erstellen und anmelden](/tutorials/general/account/create-account-and-sign-in).

## Startseite öffnen

Klicke in der linken Seitenleiste auf **Dashboard**. Oben steht „Willkommen im Dashboard! Hier findest Du eine Übersicht über all Deine aktiven Produkte.“

![Ausgeklappte Seitenleiste des Dashboards mit markiertem Eintrag „Dashboard“](images/01-seitenleiste-dashboard.webp)

Darunter findest Du unter anderem:

- Hinweise, z.B. „Du hast 1 neue Supportantwort“ mit dem Button **Zum Ticket** oder eine **Eingehende Server-Übertragung** mit **Annehmen** und **Ablehnen**.
- Deine Produkte in Tabs, mit Suche, Filter und Ansichtswechsel.
- Die Checkliste **Dein Start bei EmeraldHost** und den Bereich **Entdecken**.

## Produkte finden

Deine Produkte sind auf vier Tabs verteilt: **Gameserver**, **Rootserver**, **TeamSpeak** und **Domain**. Die Zahl neben jedem Tab zeigt, wie viele Produkte Du dort hast. Auf dem Handy wählst Du den Bereich über ein Auswahlfeld statt über Tabs.

1. **Tab wählen**\
   Klicke auf den Tab des Produkts, das Du suchst.

   ![Tabs der Produktliste auf dem Dashboard mit markiertem Tab „Gameserver“ (1), darunter das markierte Suchfeld „Suchen...“ (2) und rechts die Symbole für Ansicht und Filter](images/01-produkte-tab-und-suche.webp)

2. **Suchen**\
   Tippe in das Feld **Suchen...** einen Teil des Namens ein. Die Suche durchsucht nur den Anzeigenamen Deiner Server, bei Domains den Domainnamen.

3. **Produkt öffnen**\
   Klicke auf die Karte oder die Zeile des Produkts. Es öffnet sich seine Verwaltung.

Hast Du in einem Bereich noch kein Produkt, siehst Du dort einen Button wie **Gameserver mieten**, **Rootserver mieten**, **TeamSpeak Server mieten** oder **Domain registrieren**. Wie eine Bestellung abläuft, erklärt [Server bestellen](/tutorials/general/billing/order-a-server).

> [!TIP]
> Solange eine neue Bestellung noch eingerichtet wird, siehst Du in der Liste einen Platzhalter. Sobald der Server bereit ist, erscheint er dort mit seinem Status.

### Ansicht und Filter

Rechts über der Liste wechselst Du mit den zwei Symbolen zwischen der Kachelansicht und der Listenansicht. Domains zeigt das Dashboard immer als Liste.

Über das Symbol **Filter** daneben legst Du fest, wie die Liste aussieht:

![Geöffnetes Menü „Filter“ (Symbol markiert) rechts über der Produktliste mit den Feldern Standard-Tab, Status, Sortierung und Datum](images/04-ansicht-und-filter.webp)

| Einstellung | Auswahl |
| --- | --- |
| **Standard-Tab** | **Automatisch (meistgenutzt)**, **Zuletzt verwendet** oder ein fester Tab, der beim Öffnen des Dashboards angezeigt wird |
| **Status** | **Keine Status-Sortierung**, **Online zuerst**, **Offline zuerst** (nicht bei Domains) |
| **Sortierung** | **Name (A-Z)**, **Name (Z-A)**, **Produkt (A-Z)**, **Produkt (Z-A)** (Produkt nicht bei Domains) |
| **Datum** | Nach Ablaufdatum oder Erstelldatum, jeweils in beide Richtungen |

Weicht eine dieser Einstellungen vom Standard ab, stellst Du sie mit **Zurücksetzen** auf den Ausgangszustand zurück.

> [!NOTE]
> Ansicht und Filter merkt sich Dein Browser, nicht Dein Konto. Auf einem anderen Gerät oder in einem anderen Browser siehst Du wieder die Standardansicht.

## Schnellaktionen nutzen

Für die häufigsten Aufgaben musst Du die Verwaltung eines Servers nicht öffnen. Jede Karte und jede Zeile hat rechts ein Menü mit drei Punkten (**Aktionen**).

![Kachel eines Gameservers mit geöffnetem Menü „Aktionen“ (drei Punkte, markiert) bei einem laufenden Server mit den Einträgen Anzeigen, Stoppen, Neustarten, Anzeigename ändern und Verlängern](images/02-schnellaktionen-menue.webp)

| Aktion | Was passiert |
| --- | --- |
| **Anzeigen** | Öffnet die Verwaltung des Servers |
| **Starten**, **Stoppen**, **Neustarten** | Steuert den Server. Beim Stoppen und Neustarten fragt das Dashboard vorher nach. |
| **Anzeigename ändern** | Ändert den Namen, unter dem Du den Server im Dashboard siehst |
| **Verlängern** | Öffnet die Verlängerung des Servers |
| **Jetzt umwandeln** | Erscheint bei einem Test-Server statt **Verlängern** und übernimmt ihn als regulären Server |

Welche Einträge Du siehst, hängt vom Zustand des Servers und von Deinen Rechten im Team ab:

- **Starten**, **Stoppen** und **Neustarten** brauchen das Team-Recht **Starten & Stoppen**.
- **Anzeigename ändern** braucht das Team-Recht **Anzeigename ändern** und fehlt bei abgelaufenen oder gesperrten Servern.
- **Verlängern** sieht nur der Team-Inhaber. Das Recht **Server & Domains verlängern** lässt sich keiner anderen Rolle geben.

Mehr dazu findest Du unter [Server verlängern](/tutorials/general/billing/renew-services), [Test-Server](/tutorials/general/billing/trial-server) und [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).

## Seitenleiste und Kopfzeile

In der linken Seitenleiste erreichst Du alle Bereiche, die nicht zu einem einzelnen Produkt gehören:

| Eintrag | Inhalt |
| --- | --- |
| **Dashboard** | Startseite mit Deinen Produkten |
| **Guthaben aufladen** | Öffnet den Dialog zum Aufladen Deines Guthabens, siehe [Guthaben aufladen](/tutorials/general/billing/top-up-balance) |
| **Meine Teams** | Deine Teams, Mitglieder und Einladungen, siehe [Teams erstellen und wechseln](/tutorials/general/teams/create-and-switch-teams) |
| **Affiliate** | Das Partnerprogramm, siehe [Partnerprogramm nutzen](/tutorials/general/account/use-partner-program) |
| **Spenden** | Deine Spendenseite, siehe [Spenden empfangen](/tutorials/general/billing/receive-donations) |
| **Meine Geschenke** | Nur sichtbar, wenn Du Geschenke aus einem Aktionskalender hast: offene, eingelöste und abgelaufene Codes, siehe [Geschenke verwalten](/tutorials/general/account/my-gifts) |
| **Rechnungen** | Zahlungen und Rechnungen, siehe [Rechnungen herunterladen](/tutorials/general/billing/download-invoices) |
| **Support** | Deine Support-Tickets, siehe [Support-Ticket erstellen](/tutorials/general/create-support-ticket) |
| **Ticket erstellen** | Neues Support-Ticket |
| **Community Discord** | Unser Discord-Server |

**Support** siehst Du nur mit dem Team-Recht **Tickets anzeigen** oder **Tickets erstellen**, **Ticket erstellen** nur mit **Tickets erstellen**. Eine Zahl neben **Support** zeigt, in wie vielen Tickets unser Support auf Deine Antwort wartet.

Oben rechts in der Kopfzeile findest Du:

- Die Glocke mit den Tabs **Benachrichtigungen** und **Neuigkeiten**. Mehr dazu unter [Benachrichtigungen einstellen](/tutorials/general/account/manage-notifications).
- **Team-Aktivität**: Gehören zu Deinem Team weitere Mitglieder, siehst Du hier, wer gerade **Aktiv**, **Abwesend** oder **Offline** ist.
- Dein Avatar: Ein Klick öffnet ein Menü mit **Konto**, **Meine Teams**, **Guthaben aufladen**, **Gutschein einlösen** und **Abmelden**.

Unter **Konto** verwaltest Du Profil, Sicherheit, Rechnungsdaten, Benachrichtigungen und mehr. Wie das geht, erklärt [Profil und Rechnungsdaten verwalten](/tutorials/general/account/manage-profile-and-billing-details).

Unten in der Seitenleiste lädt Dich die Karte **Dein Feedback zählt** ein, uns Deine Meinung zu schreiben. Dasselbe bietet die Karte **Wie gefällt Dir das neue Dashboard?** auf der Startseite. Beide öffnen über **Feedback geben** denselben Dialog, siehe [Feedback geben](/tutorials/general/account/give-feedback).

### Hinweis „Support-Sitzung aktiv“

Siehst Du oben im Dashboard den Hinweis **Support-Sitzung aktiv**, arbeitet unser Support gerade in Deinem Konto und hat dafür einzelne oder alle Server gesperrt. Ein Badge daneben zeigt, wie viele Server gesperrt sind. Gesperrte Server kannst Du ansehen, aber nicht ändern. Mit dem Ende der Sitzung enden auch alle Sperren. Was die einzelnen Badges bedeuten, erklärt der Abschnitt **Support-Sitzung in Deinem Konto** unter [Support-Ticket erstellen](/tutorials/general/create-support-ticket).

## Team wechseln

Alles, was Du im Dashboard siehst, gehört zu Deinem aktuellen Team. Ein Team ist eine Gruppe von Nutzern, die sich Server und Domains teilt. Jedes Konto hat ein eigenes persönliches Team.

Den Namen Deines aktuellen Teams siehst Du am Computer oben in der linken Seitenleiste. Gehörst Du zu mehreren Teams, wechselst Du so:

1. **Team-Auswahl öffnen**\
   Klicke oben in der Seitenleiste auf den Namen Deines aktuellen Teams. Auf dem Handy öffnest Du stattdessen das Menü hinter Deinem Avatar.

   ![Seitenleiste mit geöffneter Team-Auswahl, markiert der Name des aktuellen Teams oben in der Seitenleiste](images/01-team-auswahl-oeffnen.webp)

2. **Team wählen**\
   Klicke auf das gewünschte Team. Hast Du viele Teams, hilft Dir das Feld **Team suchen**.

3. **Wechsel prüfen**\
   Es erscheint die Meldung **Team gewechselt**. Die Startseite zeigt jetzt die Produkte des neuen Teams.

> [!NOTE]
> Wechselst Du das Team in einem anderen Browser-Tab oder auf einem anderen Gerät, zieht das Dashboard hier nach. Öffnest Du einen Link zu einem Server eines anderen Teams, wechselt das Dashboard automatisch in dieses Team und zeigt „Diese Seite gehört zum Team …, deshalb arbeitest Du jetzt dort.“

## Checkliste und Entdecken

Unter Deinen Produkten hilft Dir die Checkliste **Dein Start bei EmeraldHost** bei den ersten Schritten, z.B. **Geburtsdatum setzen**, **2FA oder Passkey aktivieren** oder **Rechnungsadresse vervollständigen**. Ein Klick auf den Button eines Schritts bringt Dich direkt zur passenden Seite. Mit **Schritt ausblenden** blendest Du einen Schritt aus, den Du nicht erledigen möchtest.

![Checkliste „Dein Start bei EmeraldHost“ mit markiertem Button „Eintragen“ beim Schritt „Geburtsdatum setzen“; das X daneben blendet einen Schritt aus](images/03-checkliste-dein-start.webp)

Im Bereich **Entdecken** findest Du aktuelle Aktionen, das Partnerprogramm, Guthaben zum Verschenken, Deine Spendenseite und unseren Community Discord.

## Nächste Schritte

- [Profil und Rechnungsdaten verwalten](/tutorials/general/account/manage-profile-and-billing-details)
- [Zwei-Faktor-Authentifizierung einrichten](/tutorials/general/account/set-up-two-factor-authentication)
- [Benachrichtigungen einstellen](/tutorials/general/account/manage-notifications)

Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
