---
slug: "berechtigungsschluessel-erstellen"
language: "de"
title: "So vergibst Du Admin-Rechte auf Deinem TeamSpeak-Server per Token"
description: "Einen Berechtigungsschlüssel (Token) für eine Servergruppe erstellen, im TeamSpeak-Client einlösen und nicht mehr benötigte Tokens löschen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
cta: "teamspeak"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin-Rechte per Token"
sort: 2
related: ["teamspeak/overview-and-settings", "teamspeak/serverquery-login", "teamspeak/reinstall-server", "teamspeak/manage-bans"]
---

Mit einem **Token** gibst Du Dir selbst oder anderen Nutzern Rechte auf Deinem TeamSpeak-Server, z.B. Admin-Rechte. Ein Token ist ein Berechtigungsschlüssel (in TeamSpeak „Privilege Key“ genannt): eine lange Zeichenfolge, die beim Einlösen im TeamSpeak-Client den Nutzer einer bestimmten Servergruppe zuordnet. So holst Du Dir nach der Bestellung oder nach einer Neuinstallation die Admin-Rechte auf Deinen Server.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 2:09](https://www.youtube.com/watch?v=HBYagU8C3Xk&t=129s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=HBYagU8C3Xk

## Voraussetzungen

- Dein TeamSpeak-Server läuft. Die Servergruppen und Tokens werden live von Deinem Server geladen.
- In Deinem Team hast Du das Recht **Berechtigungsschlüssel (Tokens)**.

> [!CAUTION]
> Wer einen Token für eine Admin-Gruppe einlöst, kann Deinen Server danach verwalten. Gib solche Tokens nur an Personen weiter, denen Du vertraust.

## Token erstellen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines TeamSpeak-Servers.

2. **Tokens öffnen**\
   Klicke in der linken Seitenleiste auf **Tokens**.

   ![Seitenleiste des TeamSpeak-Servers mit der Gruppe „Verwaltung“ und markiertem Eintrag „Tokens“ (1)](images/02-tokens-oeffnen.webp)

3. **Neuen Token anlegen**\
   Klicke auf **Token erstellen**. Es öffnet sich der Dialog **Token erstellen**.

   ![Seite „Tokens“ mit zwei Tokens und markierter Schaltfläche „Token erstellen“ (1)](images/03-token-erstellen-button.webp)

4. **Servergruppe wählen**\
   Wähle unter **Server-Gruppe** die Gruppe, die der Nutzer bekommen soll. Für volle Admin-Rechte wählst Du die Gruppe „Server Admin“. Angeboten werden nur die normalen Servergruppen Deines Servers.

   ![Dialog „Token erstellen“ mit markiertem Feld „Server-Gruppe“ mit „Server Admin“ (1), darunter die Beschreibung „Admin für Luca“](images/04-token-erstellen.webp)

5. **Beschreibung eintragen**\
   Trag optional unter **Beschreibung** ein, wofür oder für wen der Token ist, z.B. „Admin für Luca“. So erkennst Du ihn später in der Liste wieder.

6. **Token erstellen**\
   Klicke auf **Erstellen**. Du erhältst die Meldung „Dein Token wurde erstellt.“ und der Token erscheint in der Liste.

> [!NOTE]
> Erscheint die Meldung „Die Servergruppen konnten gerade nicht geladen werden. Versuch es gleich noch einmal.“, ist Dein Server gerade nicht erreichbar. Prüfe in der **Übersicht**, ob er läuft, und starte ihn bei Bedarf.

## Token kopieren

Die Liste zeigt zu jedem Token die **Beschreibung**, den **Token** selbst und die **Gruppe**.

1. **Token anzeigen**\
   Der Token ist zunächst verdeckt. Klicke in der Spalte **Token** auf das Augen-Symbol (**Passwort anzeigen**), um ihn sichtbar zu machen.

   ![Token-Liste mit zwei Tokens und markiertem Augen-Symbol in der Spalte „Token“ (1)](images/05-token-anzeigen.webp)

2. **Token kopieren**\
   Klicke auf den Token. Er wird in Deine Zwischenablage kopiert.

Bei vielen Tokens hilft Dir das Suchfeld **Tokens durchsuchen...**.

## Token im TeamSpeak-Client einlösen

1. **Mit dem Server verbinden**\
   Verbinde Dich im TeamSpeak-Client mit Deinem Server. Die Adresse findest Du in der **Übersicht** unter **IP-Adresse**.

2. **Token einlösen**\
   Nutze im TeamSpeak-Client die Funktion zum Einlösen eines Privilege Keys und füge dort den kopierten Token ein.

3. **Rechte prüfen**\
   Nach dem Einlösen gehört der Nutzer, der den Token eingelöst hat, zur gewählten Servergruppe. Fährst Du in der **Übersicht** im Server Baum mit der Maus über diesen Nutzer, siehst Du unter **Gruppen**, welchen Gruppen er angehört.

   ![Ausschnitt des Server Baums mit dem Nutzer „Luca“ im Channel Lobby und seinem Hinweisfenster mit markiertem Bereich „Gruppen“ mit „Server Admin“ (1)](images/06-gruppen-pruefen.webp)

> [!TIP]
> Mit Admin-Rechten kannst Du im TeamSpeak-Client auch einen ServerQuery-Zugang anlegen. Wie das geht, erfährst Du unter [ServerQuery Login](/tutorials/teamspeak/serverquery-login).

## Token löschen

Einen Token, den Du nicht mehr brauchst oder versehentlich weitergegeben hast, solltest Du löschen.

1. **Menü öffnen**\
   Klicke in der Zeile des Tokens rechts auf das Menü (**…**) und wähle **Löschen**.

2. **Löschen bestätigen**\
   Im Dialog **Token löschen** siehst Du noch einmal, welchen Token Du löschst. Klicke auf **Löschen**. Du erhältst die Meldung „Der Token wurde gelöscht.“

> [!IMPORTANT]
> Ein gelöschter Token kann nicht wiederhergestellt werden. Brauchst Du ihn doch, erstelle einen neuen.

## Nach einer Neuinstallation

Bei einer Neuinstallation wird Dein Server komplett neu angelegt. Dabei gehen auch alle Gruppenzuordnungen verloren. Erstelle danach einen neuen Token für die Gruppe „Server Admin“ und löse ihn ein, um wieder Admin-Rechte zu bekommen. Mehr dazu unter [TeamSpeak-Server neu installieren](/tutorials/teamspeak/reinstall-server).

> [!TIP]
> Wie Du Bans auf Deinem Server wieder aufhebst, erfährst Du unter [Bans aufheben](/tutorials/teamspeak/manage-bans). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
