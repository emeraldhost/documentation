---
slug: "passkeys-einrichten"
language: "de"
title: "So richtest Du Passkeys für Dein Konto ein"
description: "Passkeys hinzufügen, Dich ohne Passwort anmelden, Passkeys als zweiten Faktor nutzen und nicht mehr benötigte Passkeys entfernen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Passkeys einrichten"
sort: 5
related: ["general/account/set-up-two-factor-authentication", "general/account/create-account-and-sign-in", "general/account/connect-social-logins", "general/account/manage-sessions-and-login-history"]
---

Ein **Passkey** ersetzt Dein Passwort durch Dein Gerät: Du bestätigst die Anmeldung z.B. per Fingerabdruck, Gesichtserkennung oder mit einem Sicherheitsschlüssel, statt ein Passwort einzutippen. Deine Passkeys verwaltest Du in Deinem Konto unter **Sicherheit**.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 0:29](https://www.youtube.com/watch?v=_H234hyZNR0&t=29s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=_H234hyZNR0

## Voraussetzungen

- Ein Gerät und ein Browser, die Passkeys unterstützen. Unterstützt Dein Browser keine Passkeys, zeigt der Dialog **Passkeys verwalten** den Hinweis „Dein Browser unterstützt keine Passkeys.“
- Der **E-Mail-Einmalcode** ist deaktiviert. Solange er aktiv ist, kannst Du keine Passkeys nutzen. Mehr dazu unter [Zwei-Faktor-Authentifizierung einrichten](/tutorials/general/account/set-up-two-factor-authentication).

## Passkey hinzufügen

1. **Sicherheit öffnen**\
   Klicke oben rechts auf Dein Profilbild bzw. Deinen Benutzernamen und wähle **Konto**. Klicke in der linken Seitenleiste unter **Profil** auf **Sicherheit**.

2. **Passkeys verwalten**\
   Klicke in der Karte **Passkeys** auf **Verwalten** und bestätige im Dialog **Passwort bestätigen** Dein Passwort. Hat Dein Konto kein Passwort, bestätigst Du über einen verbundenen Anbieter oder einen Code per E-Mail. Es öffnet sich der Dialog **Passkeys verwalten**.

   ![Karte „Passkeys“ unter Sicherheit mit markiertem Button „Verwalten“](images/02-passkeys-verwalten.webp)

3. **Namen vergeben**\
   Trag unter **Name** eine Bezeichnung ein, an der Du das Gerät später erkennst, z.B. „MacBook Touch ID“. Ohne Namen lässt sich kein Passkey hinzufügen.

   ![Dialog „Passkeys verwalten“ mit einem vorhandenen Passkey; Feld „Name“ mit „MacBook Touch ID“ und Button „Passkey hinzufügen“, gemeinsam markiert (1)](images/03-passkey-namen-vergeben.webp)

4. **Passkey hinzufügen**\
   Klicke auf **Passkey hinzufügen**. Ist bereits die Authenticator-App oder ein anderer Passkey aktiv, bestätigst Du zuerst im Dialog **Mit Deinem zweiten Faktor bestätigen**.

5. **Am Gerät bestätigen**\
   Dein Browser oder Betriebssystem fragt Dich jetzt nach der Bestätigung, z.B. per Fingerabdruck, Gesichtserkennung oder Sicherheitsschlüssel. Bestätige das. Danach erscheint die Meldung „Passkey hinzugefügt.“ und die Karte **Passkeys** zeigt, wie viele Passkeys aktiv sind.

Den Namen eines Passkeys kannst Du später nicht mehr ändern. Wähle ihn deshalb so, dass Du das Gerät auch in ein paar Monaten noch zuordnen kannst.

> [!WARNING]
> Für Passkeys gibt es keine Wiederherstellungscodes. Verlierst Du den Zugriff auf alle Geräte mit Deinen Passkeys und hast keine Authenticator-App eingerichtet, kann nur noch unser [Support](https://emeraldhost.de/de/support) Dich wieder einloggen. Hinterlege deshalb am besten mehrere Passkeys, z.B. auf Smartphone und Laptop, oder richte zusätzlich die Authenticator-App ein.

## Mit Passkey anmelden

1. **Anmeldeseite öffnen**\
   Klicke auf emeraldhost.de oben rechts auf **Anmelden**.

2. **Passkey wählen**\
   Klicke auf **Mit Passkey anmelden**. E-Mail-Adresse und Passwort brauchst Du dafür nicht.

   ![Anmeldeseite mit markiertem Button „Mit Passkey anmelden“](images/02-mit-passkey-anmelden.webp)

3. **Am Gerät bestätigen**\
   Wähle Deinen Passkey aus und bestätige an Deinem Gerät, z.B. per Fingerabdruck oder Gesichtserkennung.

Klappt das nicht, siehst Du die Meldung „Die Anmeldung mit Passkey ist fehlgeschlagen. Bitte versuche es erneut oder nutze Dein Passwort.“ Du kannst Dich dann wie gewohnt mit Deinem Passwort anmelden.

## Passkey als zweiter Faktor

Sobald Du einen Passkey hinzugefügt hast, schützt er Dein Konto auch als zweiter Faktor. Meldest Du Dich mit Passwort oder über Discord, Google oder Twitch an, öffnet sich danach der Dialog **Mit Passkey bestätigen**. Klicke auf **Mit Passkey bestätigen** und bestätige an Deinem Gerät.

> [!IMPORTANT]
> Hast Du zusätzlich die Authenticator-App eingerichtet, kannst Du im Dialog über **Authenticator-App oder Wiederherstellungscode verwenden** auf den App-Code ausweichen. Ohne Authenticator-App gibt es diese Ausweichmöglichkeit nicht. Halte also ein Gerät mit Deinem Passkey bereit, wenn Du Dich auf einem neuen Rechner anmeldest.

## Passkeys im Überblick

Im Dialog **Passkeys verwalten** siehst Du alle Passkeys Deines Kontos mit ihrem Namen. Darunter steht, wann Du den Passkey zuletzt genutzt hast („Zuletzt genutzt …“) oder „Noch nicht genutzt“. So erkennst Du Passkeys von Geräten, die Du nicht mehr verwendest.

## Passkey entfernen

1. **Passkeys verwalten öffnen**\
   Klicke unter **Sicherheit** in der Karte **Passkeys** auf **Verwalten** und bestätige Dein Passwort.

2. **Entfernen**\
   Klicke beim gewünschten Passkey auf **Entfernen**.

3. **Identität bestätigen**\
   Bestätige im Dialog **Mit Deinem zweiten Faktor bestätigen** mit einem Passkey oder einem Code aus Deiner Authenticator-App. Danach erscheint die Meldung „Passkey entfernt.“

Entferne einen Passkey am besten auch in Deinem Passwort-Manager bzw. auf Deinem Gerät, sobald Du ihn hier gelöscht hast. Dort bleibt er sonst gespeichert, funktioniert bei uns aber nicht mehr.

> [!NOTE]
> Ist der Passkey Deine einzige Möglichkeit, Dich anzumelden, weil Dein Konto kein Passwort und keinen verbundenen Anbieter hat, ist **Entfernen** gesperrt. Der Hinweis lautet dann „Dieser Passkey ist Deine einzige Anmeldemöglichkeit. Lege zuerst ein Passwort fest oder verknüpfe einen Anbieter.“

> [!TIP]
> Über jeden neuen oder entfernten Passkey informieren wir Dich per E-Mail. Bekommst Du eine solche E-Mail, ohne selbst etwas geändert zu haben, prüfe unter [Sitzungen und Anmeldeverlauf verwalten](/tutorials/general/account/manage-sessions-and-login-history), welche Geräte angemeldet sind, und ändere Dein Passwort.
