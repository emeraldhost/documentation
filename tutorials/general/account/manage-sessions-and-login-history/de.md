---
slug: "sitzungen-und-anmeldeverlauf-pruefen"
language: "de"
title: "So prüfst Du Deine Sitzungen, Deinen Anmeldeverlauf und Dein E-Mail Log"
description: "Angemeldete Geräte abmelden, vergangene Anmeldungen kontrollieren und gesendete E-Mails im E-Mail Log ansehen oder erneut senden"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Sitzungen und Anmeldeverlauf"
sort: 7
related: ["general/account/set-up-two-factor-authentication", "general/account/set-up-passkeys", "general/account/create-account-and-sign-in", "general/account/manage-notifications"]
---

Unter **Aktive Sitzungen** siehst Du, auf welchen Geräten Du gerade angemeldet bist, und meldest Geräte ab, die Du nicht mehr nutzt. Der **Anmeldeverlauf** zeigt Dir vergangene Anmeldeversuche, und im **E-Mail Log** findest Du jede E-Mail, die wir Dir geschickt haben. So erkennst Du schnell, ob jemand Fremdes Zugriff auf Dein Konto hat, oder findest eine E-Mail wieder, die nicht angekommen ist.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 3:26](https://www.youtube.com/watch?v=_H234hyZNR0&t=206s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=_H234hyZNR0

## Aktive Sitzungen verwalten

Eine Sitzung entsteht jedes Mal, wenn Du Dich in einem Browser anmeldest. Sie bleibt bestehen, bis Du Dich abmeldest oder sie abläuft.

1. **Sicherheit öffnen**\
   Klicke oben rechts auf Deinen Avatar, wähle **Konto** und klicke in der Seitenleiste Deines Kontos auf **Sicherheit**.

2. **Sitzungen öffnen**\
   Klicke in der Box **Aktive Sitzungen** auf **Verwalten**. Hast Du Dein Passwort nicht kurz vorher schon bestätigt, öffnet sich zuerst der Dialog **Passwort bestätigen**. Gib dort Dein Passwort ein. Das Badge neben **Verwalten** zeigt, wie viele Sitzungen gerade aktiv sind.

   ![Box „Aktive Sitzungen“ mit dem Badge „3 aktiv“ und markiertem Button „Verwalten“](images/02-aktive-sitzungen-verwalten.webp)

3. **Geräte prüfen**\
   Der Dialog **Aktive Sitzungen** listet jedes angemeldete Gerät mit Browser, Betriebssystem, IP-Adresse und „Zuletzt aktiv“. Das Gerät, an dem Du gerade sitzt, ist mit **Dieses Gerät** markiert.

4. **Gerät abmelden**\
   Klicke beim gewünschten Gerät auf **Abmelden**. Mit **Alle anderen abmelden** meldest Du jedes Gerät außer diesem ab. Die Abmeldung passiert sofort. Es erscheint „Die Sitzung wurde beendet.“ bzw. „Alle anderen Sitzungen wurden beendet.“

   ![Dialog „Aktive Sitzungen“ mit drei Geräten, das aktuelle als „Dieses Gerät“ gekennzeichnet, mit markiertem Button „Abmelden“ (1) bei einem anderen Gerät und „Alle anderen abmelden“ (2)](images/04-geraet-abmelden.webp)

Auf dem abgemeldeten Gerät erscheint die Meldung „Du wurdest auf diesem Gerät abgemeldet.“ Außerdem schicken wir Dir eine E-Mail, dass eine Sitzung beendet wurde. Diese E-Mail lässt sich nicht abschalten.

> [!NOTE]
> **Alle anderen abmelden** setzt „Angemeldet bleiben“ überall zurück, auch auf diesem Gerät. Du bleibst hier zwar angemeldet, wirst aber nach Ablauf Deiner aktuellen Sitzung nicht mehr automatisch wieder angemeldet.

Die Sitzung, die Du gerade nutzt, kannst Du hier nicht beenden. Dafür meldest Du Dich über Deinen Avatar mit **Abmelden** ab.

## Anmeldeverlauf ansehen

Der Anmeldeverlauf listet alle Anmeldungen bei Deinem Konto, auch fehlgeschlagene.

1. **Anmeldeverlauf öffnen**\
   Klicke in der Seitenleiste Deines Kontos unter **Aktivität** auf **Anmeldeverlauf**. Alternativ klickst Du auf der Seite **Sicherheit** in der Box **Anmeldeverlauf** auf **Ansehen**.

2. **Zeitraum und Suche nutzen**\
   Über das Auswahlfeld rechts wählst Du das Jahr. Mit dem Feld **Suchen...** filterst Du z.B. nach Browser, Betriebssystem oder IP-Adresse.

3. **Einträge prüfen**\
   Jede Zeile zeigt **Zeitpunkt**, **Gerät**, **Land**, **IP-Adresse** und **Status**.

   ![Tabelle „Anmeldeverlauf“ mit Zeitpunkt, Gerät, Land, IP-Adresse und Status, markiert ein Eintrag mit Status „2FA abgewehrt“](images/03-anmeldeverlauf-eintraege.webp)

| Status | Bedeutung |
| --- | --- |
| **Erfolgreich** | Die Anmeldung hat geklappt. |
| **Fehlgeschlagen** | Jemand hat sich mit Deinem Konto, aber einem falschen Passwort anzumelden versucht. |
| **2FA abgewehrt** | Das Passwort war richtig, der zweite Faktor aber falsch. Die Anmeldung wurde abgewehrt. |

Einträge bleiben 90 Tage gespeichert, ältere Anmeldungen verschwinden aus der Liste. Ein Anmeldeversuch mit einer E-Mail-Adresse, die zu keinem Konto gehört, erscheint nirgends.

> [!TIP]
> Mehrere Einträge mit **2FA abgewehrt**, die Du nicht selbst ausgelöst hast, bedeuten: Jemand kennt Dein Passwort. Ändere es dann sofort, wie im nächsten Abschnitt beschrieben.

## Wenn Du eine fremde Anmeldung entdeckst

Siehst Du ein Gerät, einen Ort oder eine Anmeldung, die Du nicht kennst, gehe so vor:

1. **Passwort ändern**\
   Ändere Dein Passwort auf der Seite **Sicherheit** in der Box **Passwort**. Dabei werden alle anderen Geräte automatisch abgemeldet. Mehr dazu unter [Konto erstellen und anmelden](/tutorials/general/account/create-account-and-sign-in).

2. **Andere Geräte abmelden**\
   Prüfe unter **Aktive Sitzungen**, dass nur noch Deine Geräte übrig sind, und nutze bei Bedarf **Alle anderen abmelden**.

3. **Zweiten Faktor einrichten**\
   Schütze Dein Konto zusätzlich mit einer [Zwei-Faktor-Authentifizierung](/tutorials/general/account/set-up-two-factor-authentication) oder einem [Passkey](/tutorials/general/account/set-up-passkeys).

4. **Support informieren**\
   Hast Du den Verdacht, dass jemand Änderungen an Deinem Konto oder Deinen Servern vorgenommen hat, öffne ein [Support-Ticket](/tutorials/general/create-support-ticket).

## E-Mail Log nutzen

Im E-Mail Log siehst Du alle E-Mails, die wir Dir gesendet haben. Das hilft Dir, wenn eine E-Mail nicht angekommen ist oder Du sie gelöscht hast.

1. **E-Mail Log öffnen**\
   Klicke in der Seitenleiste Deines Kontos unter **Aktivität** auf **E-Mail Log**.

2. **E-Mail finden**\
   Wähle rechts das Jahr und suche über das Feld **Suchen...**. Jede Zeile zeigt **Betreff**, **Kategorie**, **Ressource** (z.B. den betroffenen Server) und **Gesendet**.

3. **Ansehen oder erneut senden**\
   Öffne in der Zeile das Menü mit den drei Punkten. Mit **Ansehen** öffnest Du die E-Mail genau so, wie wir sie verschickt haben. Mit **Erneut senden** schicken wir sie noch einmal an Deine aktuelle E-Mail-Adresse.

   ![E-Mail Log mit geöffnetem Drei-Punkte-Menü einer E-Mail, markiert das Menü mit „Ansehen“ und „Erneut senden“](images/03-email-log-ansehen-erneut-senden.webp)

> [!NOTE]
> E-Mails mit Codes oder Links, die Zugriff auf Dein Konto geben (z.B. Anmeldecode, Passwort zurücksetzen, Kontolöschung oder Team-Einladung), stehen als „Sicherheitsrelevante E-Mail (Inhalt geschützt)“ in der Liste. Sie kannst Du weder ansehen noch erneut senden. Das Menü fehlt auch bei jeder anderen E-Mail, deren Inhalt nicht gespeichert ist. Fordere in diesem Fall eine neue E-Mail an, z.B. über **Passwort vergessen?** auf der Anmeldeseite.

**Erneut senden** kannst Du bis zu 5-mal pro Stunde. Kommt eine E-Mail auch danach nicht an, prüfe Deinen Spam-Ordner und ob Deine E-Mail-Adresse unter **Mein Profil** stimmt, siehe [Profil und Rechnungsdaten verwalten](/tutorials/general/account/manage-profile-and-billing-details).

> [!TIP]
> Welche Nachrichten Dich per E-Mail erreichen, legst Du selbst fest. Wie das geht, erfährst Du unter [Benachrichtigungen einstellen](/tutorials/general/account/manage-notifications).
