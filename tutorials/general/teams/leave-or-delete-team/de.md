---
slug: "team-verlassen-oder-loeschen"
language: "de"
title: "So verlässt Du ein Team, entfernst Mitglieder oder löschst ein Team"
description: "Mitglieder aus dem Team entfernen, ein Team verlassen und ein eigenes Team löschen, mit allen Voraussetzungen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Team verlassen oder löschen"
sort: 4
related: ["general/teams/create-and-switch-teams", "general/teams/manage-roles-and-permissions", "general/teams/transfer-services", "general/account/delete-account-and-export-data"]
---

Ob ein Mitglied gehen soll, Du selbst ein Team verlassen möchtest oder ein Team nicht mehr gebraucht wird: Hier erfährst Du, wie Du **Mitglieder entfernst**, ein **Team verlässt** und ein eigenes **Team löschst** und was Du vorher beachten musst.

## Mitglied entfernen

Mitglieder entfernen darf der Inhaber und jedes Mitglied mit dem Recht **Mitglieder entfernen**. Du kannst nur Mitglieder entfernen, die unter Deiner eigenen Rolle stehen. Den Inhaber kann niemand entfernen.

1. **Mitglieder öffnen**\
   Öffne in der linken Seitenleiste **Meine Teams** und klicke beim aktuellen Team auf **Mitglieder**. Bei einem Team unter **Weitere Teams** findest Du **Mitglieder** im Menü (**⋮**) seiner Karte.

2. **Mitglied auswählen**\
   Klicke auf das Mitglied, das Du entfernen möchtest.

   ![Mitgliederliste im Dialog „Mitglieder“ mit dem ausgewählten Mitglied emma](images/02-mitglied-auswaehlen.webp)

3. **Entfernen wählen**\
   Klicke unter **Aus dem Team entfernen** auf **Entfernen**. Es öffnet sich der Dialog **Mitglied entfernen**.

   ![Feld „Aus dem Team entfernen“ im Dialog „Mitglieder“ mit markiertem Button „Entfernen“](images/03-entfernen-waehlen.webp)

4. **SFTP-Passwörter zurücksetzen**\
   Lass **SFTP-Passwörter für alle Gameserver in diesem Team zurücksetzen** angehakt. So kann das Mitglied nicht mehr mit gespeicherten Zugangsdaten auf die Dateien zugreifen.

5. **Bestätigen**\
   Klicke auf **Mitglied entfernen**. Das Mitglied verliert sofort den Zugriff auf alle Server und Domains des Teams.

   ![Dialog „Mitglied entfernen“ mit angehaktem Kästchen „SFTP-Passwörter für alle Gameserver in diesem Team zurücksetzen“ (1) und Button „Mitglied entfernen“ (2)](images/04-sftp-passwoerter-zuruecksetzen.webp)

> [!IMPORTANT]
> Das SFTP-Passwort gilt für alle Gameserver im Team. Nach dem Zurücksetzen brauchen auch alle anderen Mitglieder die neuen Zugangsdaten. Das Zurücksetzen passiert nur, wenn das entfernte Mitglied Zugriff auf den Datei-Browser oder die SFTP-Zugangsdaten hatte. Wo Du die neuen Daten findest, steht unter [SFTP-Verbindung herstellen](/tutorials/gameserver/establish-sftp-connection).

## Team verlassen

Jedes Mitglied außer dem Inhaber kann ein Team verlassen. **Team verlassen** findest Du bei Teams, in denen Du gerade nicht arbeitest. Möchtest Du Dein aktuelles Team verlassen, wechselst Du zuerst in ein anderes Team.

1. **Meine Teams öffnen**\
   Klicke in der linken Seitenleiste auf **Meine Teams**.

2. **Team verlassen wählen**\
   Klicke unter **Weitere Teams** auf das Menü (**⋮**) des Teams und wähle **Team verlassen**.

   ![Karte eines Teams unter „Weitere Teams“, in dem Du Moderator bist, mit geöffnetem Menü (⋮) und markiertem Eintrag „Team verlassen“](images/02-team-verlassen-waehlen.webp)

3. **Bestätigen**\
   Klicke im Dialog **Team verlassen** erneut auf **Team verlassen**.

Danach hast Du keinen Zugriff mehr auf die Server und Domains des Teams, und der Inhaber bekommt eine Benachrichtigung. Hattest Du Zugriff auf den Datei-Browser oder die SFTP-Zugangsdaten, setzt das Dashboard die SFTP-Passwörter der Gameserver im Team zurück.

> [!NOTE]
> Als Inhaber kannst Du Dein eigenes Team nicht verlassen. Du kannst es nur löschen.

## Inhaber wechseln

Den Inhaber eines Teams kannst Du nicht ändern. Soll jemand anderes Deine Server übernehmen, überträgst Du die Server einzeln an diese Person. Wie das geht, erfährst Du unter [Server in ein anderes Team verschieben oder übertragen](/tutorials/general/teams/transfer-services). Für Domains gibt es eine eigene Anleitung: [Domain an ein anderes Team übertragen](/tutorials/domains/transfer-domain-to-another-team).

## Team löschen

Ein Team löschen kann nur sein Inhaber. Dafür müssen diese Voraussetzungen erfüllt sein:

| Voraussetzung | Was das bedeutet |
| --- | --- |
| Kein persönliches Team | Dein persönliches Team lässt sich nie löschen. |
| Keine Server | Im Team darf kein Server mehr sein. Auch abgelaufene oder bereits gelöschte Server zählen dazu. |
| Keine Domains | Im Team darf keine Domain mehr sein. Auch abgelaufene oder bereits gelöschte Domains zählen dazu. |
| Keine offene Bestellung | Eine Bestellung, die noch auf Zahlung oder Verfügbarkeit wartet, blockiert das Löschen. |

Aktive Server und Domains verschiebst Du vorher in ein anderes Team, siehe [Server in ein anderes Team verschieben oder übertragen](/tutorials/general/teams/transfer-services).

> [!IMPORTANT]
> Abgelaufene, gesperrte oder gelöschte Server und Domains lassen sich nicht verschieben. Server und Domains, die endgültig abgelaufen, gelöscht oder zu einem anderen Anbieter umgezogen sind, bleiben dem Team trotzdem zugeordnet. Hatte ein Team schon einmal einen solchen Server oder eine solche Domain, kannst Du es selbst nicht mehr löschen. Der Eintrag **Team löschen** ist dann zwar anklickbar, das Löschen wird aber abgelehnt.

1. **In ein anderes Team wechseln**\
   **Team löschen** findest Du nur bei Teams, in denen Du gerade nicht arbeitest. Wechsle deshalb zuerst in ein anderes Team, z.B. Dein persönliches.

2. **Team löschen wählen**\
   Öffne **Meine Teams**, klicke unter **Weitere Teams** auf das Menü (**⋮**) des Teams und wähle **Team löschen**. Solange im Team noch Server oder Domains angezeigt werden, ist der Eintrag ausgegraut.

   ![Karte eines eigenen Teams ohne Server unter „Weitere Teams“ mit geöffnetem Menü (⋮) und markiertem Eintrag „Team löschen“](images/02-team-loeschen-waehlen.webp)

3. **Bestätigen**\
   Bestätige im Dialog **Team löschen** mit **Ja, Team löschen**.

> [!CAUTION]
> Das Löschen kann nicht rückgängig gemacht werden. Alle Mitglieder werden aus dem Team entfernt.

Ist noch eine Bestellung offen, erscheint der Hinweis „Dieses Team kann noch nicht gelöscht werden, weil eine Bestellung noch offen ist oder auf Verfügbarkeit wartet.“ Schließe offene Zahlungen ab oder brich sie ab, siehe [Offene Zahlung fortsetzen oder abbrechen](/tutorials/general/billing/resume-or-cancel-open-payment). Bei einer Bestellung, die auf Verfügbarkeit wartet, hilft Dir unser Support weiter.

> [!TIP]
> Möchtest Du nicht nur ein Team, sondern Dein ganzes Konto löschen, lies [Konto löschen und Daten exportieren](/tutorials/general/account/delete-account-and-export-data). Wenn etwas nicht klappt, [öffne im Dashboard ein Support-Ticket](/tutorials/general/create-support-ticket).
