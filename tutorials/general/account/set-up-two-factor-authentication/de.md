---
slug: "zwei-faktor-authentifizierung-einrichten"
language: "de"
title: "So richtest Du die Zwei-Faktor-Authentifizierung für Dein Konto ein"
description: "Dein Konto mit Authenticator-App, Wiederherstellungscodes oder E-Mail-Einmalcode absichern, sensible Aktionen bestätigen und 2FA deaktivieren"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Zwei-Faktor-Authentifizierung einrichten"
sort: 4
related: ["general/account/set-up-passkeys", "general/account/create-account-and-sign-in", "general/account/connect-social-logins", "general/account/manage-sessions-and-login-history"]
---

Bei der **Zwei-Faktor-Authentifizierung** (kurz 2FA) brauchst Du für die Anmeldung neben Deinem Passwort einen zweiten Nachweis, z.B. einen Code aus einer App auf Deinem Smartphone. Selbst wenn jemand Dein Passwort kennt, kommt er so nicht in Dein Konto. Alle Einstellungen dazu findest Du in Deinem Konto unter **Sicherheit**.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 0:29](https://www.youtube.com/watch?v=_H234hyZNR0&t=29s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=_H234hyZNR0

## Welche zweiten Faktoren es gibt

| Methode | So funktioniert sie | Kombinierbar mit |
| --- | --- | --- |
| **Zwei-Faktor-Authentifizierung** (Authenticator-App) | Eine App auf Deinem Smartphone erzeugt alle paar Sekunden einen neuen 6-stelligen Code. Für den Notfall gibt es Wiederherstellungscodes. | Passkeys |
| **Passkeys** | Du bestätigst mit Deinem Gerät, z.B. per Fingerabdruck oder Gesichtserkennung. Mehr dazu unter [Passkeys einrichten](/tutorials/general/account/set-up-passkeys). | Authenticator-App |
| **E-Mail-Einmalcode** | Wir schicken Dir bei jeder Anmeldung einen Code per E-Mail. | nichts, er steht immer allein |

Eine Authenticator-App oder ein Passkey schützt Dein Konto besser als ein Code per E-Mail. Den E-Mail-Einmalcode kannst Du nur nutzen, wenn weder die Authenticator-App noch ein Passkey aktiv ist, und umgekehrt.

## Sicherheit öffnen

Alle Schritte in dieser Anleitung beginnen auf der Seite **Sicherheit**:

1. **Konto öffnen**\
   Klicke oben rechts auf Dein Profilbild bzw. Deinen Benutzernamen und wähle **Konto**.

2. **Sicherheit wählen**\
   Klicke in der linken Seitenleiste unter **Profil** auf **Sicherheit**.

## Authenticator-App einrichten

Du brauchst dafür eine Authenticator-App auf Deinem Smartphone, die Codes nach dem TOTP-Verfahren erzeugt. TOTP steht für zeitbasierte Einmalpasswörter, die meisten Authenticator-Apps unterstützen es.

1. **Einrichtung starten**\
   Klicke in der Karte **Zwei-Faktor-Authentifizierung** auf **Aktivieren**.

   ![Karte „Zwei-Faktor-Authentifizierung“ unter Sicherheit mit markiertem Button „Aktivieren“](images/01-sicherheit-2fa-aktivieren.webp)

2. **Identität bestätigen**\
   Gib im Dialog **Passwort bestätigen** Dein aktuelles Passwort ein und klicke auf **Bestätigen**. Hast Du schon einen Passkey, bestätigst Du danach zusätzlich mit ihm.

3. **QR-Code scannen**\
   Es öffnet sich der Dialog **Zwei-Faktor-Authentifizierung aktivieren**. Scanne den QR-Code mit Deiner Authenticator-App. Klappt das nicht, kopiere den angezeigten Schlüssel unter „Scannen nicht möglich? Kopiere diesen Schlüssel in Deine Authenticator-App.“ und füge ihn in der App ein.

   ![Dialog „Zwei-Faktor-Authentifizierung aktivieren“ mit dem QR-Code (1), dem Schlüssel zum Abtippen daneben und den sechs Feldern für den Bestätigungscode (2)](images/03-qr-code-scannen.webp)

4. **Code eingeben**\
   Trag den 6-stelligen Code, den Deine App jetzt anzeigt, unter **Bestätigungscode** ein.

5. **Aktivieren**\
   Klicke auf **Aktivieren**. Die Karte zeigt danach den Hinweis **Aktiviert**.

Meldet der Dialog „Der eingegebene Zwei-Faktor-Code ist ungültig.“, prüfe, ob die Uhrzeit auf Deinem Smartphone automatisch gestellt ist. Die Codes hängen von der genauen Uhrzeit ab.

## Wiederherstellungscodes sichern

**Wiederherstellungscodes** sind Ersatzcodes für den Notfall, z.B. wenn Du Dein Smartphone verlierst. Sie werden nach dem Aktivieren nicht automatisch angezeigt, Du rufst sie selbst ab.

1. **Codes öffnen**\
   Klicke in der Karte **Zwei-Faktor-Authentifizierung** auf **Wiederherstellungscodes**.

2. **Identität bestätigen**\
   Bestätige Dein Passwort und danach im Dialog **Mit Deinem zweiten Faktor bestätigen** einen Code aus Deiner App oder Deinen Passkey.

3. **Codes speichern**\
   Der Dialog **Wiederherstellungscodes** zeigt Dir acht Codes. Klicke auf **Kopieren** oder **Herunterladen** und bewahre die Codes sicher auf, z.B. in einem Passwort-Manager.

Jeder Code funktioniert nur einmal. Mit **Neu generieren** erstellst Du einen neuen Satz, die alten Codes sind dann ungültig. Über neue Codes informieren wir Dich zusätzlich per E-Mail.

> [!CAUTION]
> Verlierst Du Dein Smartphone und hast keine Wiederherstellungscodes und keinen Passkey, kommst Du nicht mehr selbst in Dein Konto. Dann kann Dir nur noch unser [Support](https://emeraldhost.de/de/support) helfen. Speichere die Codes deshalb direkt nach dem Einrichten.

## Mit der Authenticator-App anmelden

1. **Wie gewohnt anmelden**\
   Melde Dich mit E-Mail oder Benutzername und Passwort an, oder über Discord, Google oder Twitch.

2. **Code eingeben**\
   Es öffnet sich der Dialog **Zwei-Faktor-Authentifizierung**. Gib den aktuellen 6-stelligen Code aus Deiner App ein und klicke auf **Anmelden**.

Hast Du Dein Smartphone nicht zur Hand, klicke auf **Wiederherstellungscode verwenden**, trag einen Deiner Wiederherstellungscodes ein und klicke auf **Anmelden**.

Hast Du zusätzlich einen Passkey, fragt der Dialog zuerst nach dem Passkey (**Mit Passkey bestätigen**). Über **Authenticator-App oder Wiederherstellungscode verwenden** wechselst Du zum Code, über **Stattdessen mit Passkey bestätigen** zurück zum Passkey.

## Anmeldung per E-Mail-Einmalcode

Beim **E-Mail-Einmalcode** schicken wir Dir bei jeder Anmeldung einen 6-stelligen Code an Deine E-Mail-Adresse. Diese Methode kannst Du nur aktivieren, wenn die Authenticator-App deaktiviert ist und Du keine Passkeys hast.

1. **Einrichtung starten**\
   Klicke in der Karte **E-Mail-Einmalcode** auf **Aktivieren** und bestätige Dein Passwort.

   ![Karte „E-Mail-Einmalcode“ unter Sicherheit mit markiertem Button „Aktivieren“](images/01-email-einmalcode-aktivieren.webp)

2. **Code anfordern**\
   Im Dialog **E-Mail-Einmalcode aktivieren** siehst Du unter **Code wird gesendet an** Deine E-Mail-Adresse. Klicke auf **Code senden**.

3. **Code eingeben**\
   Trag den Code aus der E-Mail unter **Bestätigungscode** ein und klicke auf **Aktivieren**.

Bei der Anmeldung öffnet sich danach nach dem Passwort der Dialog **E-Mail-Einmalcode**. Der Code ist 10 Minuten gültig. Nach fünf falschen Eingaben musst Du einen neuen Code anfordern. Ist keine E-Mail angekommen, klicke auf **Code erneut senden**.

> [!WARNING]
> Für den E-Mail-Einmalcode gibt es keine Wiederherstellungscodes. Verlierst Du den Zugriff auf Dein E-Mail-Postfach, kann nur noch unser Support Dich wieder einloggen.

Zum Abschalten klickst Du in der Karte **E-Mail-Einmalcode** auf **Deaktivieren**. Nach Deinem Passwort bestätigst Du mit einem Code per E-Mail und klickst im Dialog **E-Mail-Einmalcode deaktivieren** auf **Deaktivieren**.

## Sensible Aktionen bestätigen

Für Änderungen, die Dein Konto betreffen, fragt das Dashboard noch einmal nach, ob wirklich Du es bist:

| Abfrage | Wann sie kommt |
| --- | --- |
| **Passwort bestätigen** | z.B. beim Aktivieren und Deaktivieren der 2FA, beim Verwalten von Passkeys, beim E-Mail-Einmalcode, beim Abmelden von Sitzungen und beim Verbinden oder Trennen von Discord, Google oder Twitch. Hast Du Dein Passwort vor Kurzem bestätigt, entfällt die Abfrage. |
| **Mit Deinem zweiten Faktor bestätigen** | Sobald ein zweiter Faktor aktiv ist: beim Hinzufügen oder Entfernen eines Faktors, beim Deaktivieren der Authenticator-App, beim Anzeigen der Wiederherstellungscodes und beim Ändern von Benutzername oder E-Mail-Adresse im Profil. |

Im Dialog **Mit Deinem zweiten Faktor bestätigen** gibst Du je nach Methode einen Code aus Deiner Authenticator-App ein, bestätigst mit **Mit Passkey bestätigen** oder forderst über **Code senden** einen Code per E-Mail an. Ist die Authenticator-App aktiv, kannst Du über **Wiederherstellungscode verwenden** auch einen Wiederherstellungscode nutzen, er ist danach verbraucht.

Hat Dein Konto kein Passwort, weil Du Dich über einen Anbieter registriert hast, bestätigst Du statt mit dem Passwort über den verknüpften Anbieter, einen Passkey oder einen Code per E-Mail.

## Zwei-Faktor-Authentifizierung deaktivieren

1. **Deaktivieren wählen**\
   Klicke in der Karte **Zwei-Faktor-Authentifizierung** auf **Deaktivieren**.

2. **Identität bestätigen**\
   Bestätige Dein Passwort und danach Deinen zweiten Faktor.

3. **Deaktivieren bestätigen**\
   Im Dialog **Zwei-Faktor-Authentifizierung deaktivieren** klickst Du auf **Deaktivieren**.

> [!IMPORTANT]
> Ohne zweiten Faktor reicht wieder Dein Passwort für die Anmeldung. Dein Konto ist dann weniger geschützt. Möchtest Du nur das Smartphone wechseln, deaktiviere die 2FA, solange Du das alte Gerät noch hast, und richte sie danach mit dem neuen Gerät wieder ein.

> [!TIP]
> Mit einem Passkey kannst Du Dich noch bequemer anmelden, und er dient Dir neben der Authenticator-App als zweiter Weg in Dein Konto. Wie das geht, erfährst Du unter [Passkeys einrichten](/tutorials/general/account/set-up-passkeys). Welche Geräte gerade angemeldet sind, siehst Du unter [Sitzungen und Anmeldeverlauf verwalten](/tutorials/general/account/manage-sessions-and-login-history).
