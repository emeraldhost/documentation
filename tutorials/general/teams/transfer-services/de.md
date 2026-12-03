---
slug: "server-uebertragen"
language: "de"
title: "So verschiebst Du einen Server in ein anderes Team oder überträgst ihn an einen anderen Nutzer"
description: "Gameserver, Rootserver und TeamSpeak-Server in ein eigenes Team verschieben, an einen anderen Nutzer übertragen und Übertragungen annehmen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server übertragen"
sort: 3
related: ["general/teams/create-and-switch-teams", "general/teams/leave-or-delete-team", "gameserver/transfer-server", "domains/transfer-domain-to-another-team"]
---

Mit **Server übertragen** verschiebst Du einen Gameserver, Rootserver oder TeamSpeak-Server in ein anderes Team, das Dir gehört, oder übergibst ihn an einen anderen Nutzer. Hier erfährst Du, wie beides funktioniert, wie der Empfänger eine Übertragung annimmt und was sich danach ändert.

## Verschieben oder übertragen?

| Möglichkeit | Wann Du sie nutzt | Ablauf |
| --- | --- | --- |
| **Team wechseln** | Der Server soll in ein anderes Team, dessen Inhaber Du bist. | Sofort, ohne Bestätigung |
| **Nutzer übertragen** | Eine andere Person soll den Server künftig besitzen und bezahlen. | Anfrage, die der Empfänger innerhalb von 7 Tagen annehmen muss |

Domains überträgst Du auf einem eigenen Weg, siehe [Domain an ein anderes Team übertragen](/tutorials/domains/transfer-domain-to-another-team).

## Voraussetzungen

- Du bist **Inhaber** des Teams, in dem der Server liegt. Das Recht **Server übertragen** hat nur der Inhaber, siehe [Rollen und Rechte im Team verwalten](/tutorials/general/teams/manage-roles-and-permissions).
- Du arbeitest gerade in diesem Team.
- Der Server ist weder abgelaufen noch gesperrt.
- Für den Server läuft keine andere Transfer-Anfrage.
- Es ist kein Test-Server. Test-Server lassen sich nicht übertragen.

## Server übertragen öffnen

1. **Aktionen öffnen**\
   Öffne die Verwaltung Deines Servers und klicke oben auf das Dropdown **Aktionen**.

2. **Server übertragen wählen**\
   Wähle **Server übertragen**. Im Dialog stehen Dir die Tabs **Team wechseln** und **Nutzer übertragen** zur Verfügung.

   ![Geöffnetes Dropdown „Aktionen“ in der Server-Verwaltung (1) mit markiertem Eintrag „Server übertragen“ (2)](images/02-server-uebertragen-waehlen.webp)

Ist der Eintrag ausgegraut, fehlt Dir das Recht **Server übertragen**, der Server ist abgelaufen oder gesperrt, oder es ist ein Test-Server.

## In ein eigenes Team verschieben

1. **Team wechseln öffnen**\
   Wähle im Dialog den Tab **Team wechseln**.

2. **Ziel-Team wählen**\
   Wähle unter **Ziel-Team** eines Deiner Teams. Zur Auswahl stehen nur Teams, deren Inhaber Du bist.

3. **Server verschieben**\
   Klicke auf **Jetzt verschieben**. Die Verschiebung erfolgt sofort, und Du landest auf der Startseite des Dashboards.

   ![Dialog „Server übertragen“ mit dem Tab „Team wechseln“ (1), dem gewählten Ziel-Team max.mustermann's Team (2) und dem Button „Jetzt verschieben“ (3)](images/03-in-eigenes-team-verschieben.webp)

> [!NOTE]
> Besitzt Du keine weiteren Teams, erscheint der Hinweis „Du besitzt keine weiteren Teams, in die dieser Server verschoben werden könnte.“ Wie Du ein Team anlegst, erfährst Du unter [Team erstellen, wechseln und Mitglieder einladen](/tutorials/general/teams/create-and-switch-teams).

## An einen anderen Nutzer übertragen

1. **Nutzer übertragen öffnen**\
   Wähle im Dialog den Tab **Nutzer übertragen**.

2. **Empfänger eintragen**\
   Trag unter **Empfänger** den Benutzernamen oder die E-Mail-Adresse des neuen Inhabers ein. Der Empfänger braucht dafür ein EmeraldHost-Konto.

3. **Anfrage senden**\
   Klicke auf **Anfrage senden**. Der Empfänger hat 7 Tage Zeit, die Anfrage anzunehmen.

   ![Dialog „Server übertragen“ mit dem Tab „Nutzer übertragen“ (1), dem Feld „Empfänger“ mit dem Benutzernamen luca (2) und dem Button „Anfrage senden“ (3)](images/03-an-anderen-nutzer-uebertragen.webp)

> [!IMPORTANT]
> Prüfe den Empfänger genau. Nimmt er die Anfrage an, gehört der Server ihm, und Du hast keinen Zugriff mehr darauf.

Solange die Anfrage offen ist, zeigt die Verwaltung Deines Servers den Hinweis **Transfer ausstehend**. Mit **Transfer abbrechen** ziehst Du die Anfrage zurück.

Diese Meldungen können beim Senden erscheinen:

| Meldung | Bedeutung |
| --- | --- |
| „Kein Account mit diesem Benutzernamen oder dieser E-Mail-Adresse gefunden.“ | Prüfe die Schreibweise oder lass Dir den Benutzernamen geben. |
| „Du kannst einen Server nicht an Dich selbst übertragen.“ | Du hast Deinen eigenen Namen eingetragen. Für Deine eigenen Teams nutzt Du **Team wechseln**. |
| „Es gibt bereits eine ausstehende Transfer-Anfrage für diesen Server.“ | Brich die offene Anfrage zuerst ab. |

## Übertragung annehmen oder ablehnen

Bietet Dir jemand einen Server an, bekommst Du eine Benachrichtigung, und auf der Startseite des Dashboards erscheint **Eingehende Server-Übertragung**.

1. **Anfrage öffnen**\
   Klicke auf der Startseite des Dashboards bei der Übertragung auf **Annehmen**. Es öffnet sich der Dialog **Server-Übertragung annehmen**.

   ![Hinweis „Eingehende Server-Übertragung“ auf der Startseite des Dashboards mit markiertem Button „Annehmen“](images/01-uebertragung-annehmen.webp)

2. **Server prüfen**\
   Im ersten Schritt siehst Du die **Server-Details**: wer Dir den Server schickt, die Ausstattung und gebuchte **Addons**.

3. **Ziel-Team wählen**\
   Wähle unter **Ziel-Team** das Team, das den Server bekommen soll. Du musst Inhaber dieses Teams sein, Dein persönliches Team steht immer zur Auswahl.

   ![Dialog „Server-Übertragung annehmen“, Schritt „Team auswählen“: Auswahl „Ziel-Team“ mit max.mustermann's Team (1)](images/03-ziel-team-waehlen.webp)

4. **Transfer bestätigen**\
   Prüfe die Zusammenfassung mit Preis, Ablaufdatum und Verbindungsadresse und klicke auf **Transfer annehmen**. Danach arbeitest Du direkt im gewählten Team.

   ![Dialog „Server-Übertragung annehmen“, Schritt „Bestätigen“: Monatlicher Preis, Ablaufdatum und Verbindungsadresse des Servers Baumeister Lobby (1), darunter die Transfer-Zusammenfassung von luca an max.mustermann's Team, und Button „Transfer annehmen“ (2)](images/04-transfer-annehmen.webp)

Möchtest Du den Server nicht übernehmen, klickst Du auf **Ablehnen** und bestätigst im Dialog **Transfer ablehnen?** mit **Ablehnen**. Der Server bleibt dann beim bisherigen Inhaber, der ihn Dir später erneut anbieten kann.

## Was sich nach der Übertragung ändert

| Was | Nach der Übertragung |
| --- | --- |
| Laufzeit | Die aktuelle Laufzeit wird übernommen. |
| Kosten | Der neue Inhaber übernimmt alle zukünftigen Kosten des Servers. |
| Automatische Verlängerung | Sie wird ausgeschaltet, auch beim Verschieben in ein eigenes Team. |
| SFTP-Zugangsdaten (Gameserver) | Es gelten die SFTP-Zugangsdaten des neuen Teams. |
| Zugriff | Nur noch Mitglieder des neuen Teams sehen den Server, mit den Rechten ihrer Rolle dort. |

> [!WARNING]
> Weil die automatische Verlängerung nach jeder Übertragung aus ist, läuft der Server sonst zum Ablaufdatum ab. Schalte sie im neuen Team wieder ein, siehe [Server verlängern](/tutorials/general/billing/renew-services).

> [!TIP]
> Erstelle vor einer Übertragung an einen anderen Nutzer ein Backup, z.B. für Gameserver über [Backup erstellen](/tutorials/gameserver/create-backup). Für Gameserver gibt es außerdem die kurze Anleitung [Gameserver übertragen](/tutorials/gameserver/transfer-server).

Wenn etwas nicht klappt, [öffne im Dashboard ein Support-Ticket](/tutorials/general/create-support-ticket).
