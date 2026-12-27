---
slug: "webhooks-einrichten"
language: "de"
title: "So richtest Du Webhooks für Dein Konto ein"
description: "Ereignisse Deines Kontos automatisch an Discord, Slack, Microsoft Teams, Telegram oder Deinen eigenen Server senden"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Webhooks einrichten"
sort: 9
related: ["general/account/manage-notifications", "general/account/manage-sessions-and-login-history", "general/create-support-ticket"]
---

Mit **Webhooks** schicken wir Ereignisse Deines Kontos automatisch an eine Adresse Deiner Wahl, z.B. eine neue Ticket-Antwort oder einen ablaufenden Server direkt in Deinen Discord-Kanal. Ein Webhook ist dabei eine Internetadresse (URL), an die wir bei jedem passenden Ereignis eine Nachricht senden. Du legst fest, welche Ereignisse das sind und in welchem Format die Nachricht ankommt.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 3:08](https://www.youtube.com/watch?v=_H234hyZNR0&t=188s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=_H234hyZNR0

> [!NOTE]
> Webhooks gehören zu Deinem persönlichen Konto, nicht zu einem Team. Du kannst bis zu 50 Webhooks anlegen. Sie laufen unabhängig von Deinen Einstellungen unter **Benachrichtigungen**.

## Webhooks öffnen

1. **Konto öffnen**\
   Klicke im Dashboard oben rechts auf Dein Profilbild und wähle **Konto**.

2. **Webhooks öffnen**\
   Klicke in der Seitenleiste Deines Kontos unter **Aktivität** auf **Webhooks**. Hier siehst Du alle Webhooks mit **Name**, **URL**, **Format**, **Events**, **Status** und **Letzte Auslösung**.

## Webhook erstellen

1. **Assistenten starten**\
   Klicke auf **Webhook erstellen**. Es öffnet sich der Dialog **Webhook erstellen** mit den Schritten **Verbindung**, **Events** und **Übersicht**.

   ![Leere Webhook-Tabelle „Noch keine Webhooks“ mit markiertem Button „Webhook erstellen“](images/01-webhook-erstellen.webp)

2. **Name vergeben**\
   Trag im Schritt **Verbindung** unter **Name** eine Bezeichnung ein, an der Du den Webhook später wiedererkennst, z.B. „Eigener Server“. Der Name darf höchstens 100 Zeichen lang sein.

   ![Dialog „Webhook erstellen“ im Schritt „Verbindung“ mit Name „Eigener Server“ (1, Schritt 2), Format „Generisches JSON“ (2, Schritt 3) und einer https-URL (3, Schritt 4)](images/02-webhook-verbindung.webp)

3. **Format wählen**\
   Wähle unter **Format**, wohin die Nachricht geht. Welches Format wofür passt, siehst Du in der Tabelle unten.

4. **URL eintragen**\
   Trag unter **URL** die Zieladresse ein. Wir akzeptieren nur Adressen, die mit `https://` beginnen. Die Webhook-URL für Discord, Slack oder Microsoft Teams erzeugst Du in der jeweiligen Anwendung.

5. **Secret festlegen (optional)**\
   Wenn Du unter **Secret** einen eigenen geheimen Schlüssel einträgst, signieren wir jede Nachricht damit. So kann Dein eigener Server prüfen, dass die Nachricht wirklich von uns kommt. Für Discord, Slack, Teams und Telegram brauchst Du kein Secret.

6. **Verbindung testen**\
   Klicke im Bereich **Verbindung testen** auf **Test senden**. Wir schicken sofort eine Test-Nachricht an Deine URL und zeigen Dir das Ergebnis, z.B. „Test erfolgreich zugestellt (HTTP 200).“ Klicke anschließend auf **Weiter**.

   ![Box „Verbindung testen“ im Dialog „Webhook erstellen“ mit dem Button „Test senden“ (1) und der Meldung „Test erfolgreich zugestellt (HTTP 200).“ darunter](images/06-verbindung-testen.webp)

7. **Events auswählen**\
   Wähle im Schritt **Events** aus, bei welchen Ereignissen wir Dich benachrichtigen. Die Ereignisse sind nach Bereichen gruppiert, z.B. **Server**, **Domains** oder **Support-Tickets**. Mit dem Suchfeld **Events durchsuchen** findest Du ein Ereignis schneller. Du musst mindestens ein Event auswählen. Klicke anschließend auf **Weiter**.

   ![Dialog „Webhook erstellen“ im Schritt „Events“ mit dem Suchfeld „Events durchsuchen“ (1) und den aufgeklappten Kategorien](images/07-events-auswaehlen.webp)

8. **Webhook speichern**\
   Prüfe in der **Übersicht** Deine Angaben und klicke auf **Erstellen**. Der Webhook ist sofort aktiv.

> [!TIP]
> Setzt Du in einem Bereich den obersten Haken, z.B. **Alle Ticket-Events**, erhältst Du alle Ereignisse dieses Bereichs. Das gilt auch für Ereignisse, die wir später in diesem Bereich ergänzen.

## Verfügbare Formate

| Format | Wofür |
| ------ | ----- |
| **Generisches JSON** | Für Deinen eigenen Server oder eine eigene Anwendung. Die Nachricht enthält die Felder `event`, `type`, `occurred_at`, `resource` und `data`. |
| **Discord** | Für einen Webhook in einem Discord-Kanal. |
| **Slack** | Für einen Webhook in Slack. |
| **Microsoft Teams** | Für einen Webhook in Microsoft Teams. |
| **Telegram** | Für einen Telegram-Bot. Als URL nutzt Du `https://api.telegram.org/bot<DEIN_BOT_TOKEN>/sendMessage?chat_id=<DEINE_CHAT_ID>`. |

Bei Discord, Slack, Teams und Telegram bereiten wir die Nachricht lesbar auf, in der Sprache Deines Dashboards.

## Verfügbare Events

Welche Ereignisse Du auswählen kannst, siehst Du im Schritt **Events**. Einige Beispiele:

| Bereich | Beispiele |
| ------- | --------- |
| **Server** | **Server läuft ab**, **Server abgelaufen**, **Backup erstellt** |
| **Domains** | **Domain läuft ab**, **Domain verlängert** |
| **Zahlungen** | **Zahlung erhalten**, **Zahlung fehlgeschlagen** |
| **Bestellungen** | **Bestellung abgeschlossen**, **Bestellung fehlgeschlagen** |
| **Spenden** | **Spende erhalten** |
| **Partnerprogramm** | **Auszahlung abgeschlossen** |
| **Support-Tickets** | **Neue Ticket-Antwort**, **Ticket erstellt** |
| **Teams** | **Team-Einladung erhalten**, **Neues Teammitglied** |
| **Anmeldung** | **Neue Anmeldung erkannt** |
| **Konto** | **Passwort geändert**, **Passkey hinzugefügt** |

## Webhook testen, bearbeiten oder löschen

Jede Zeile in der Tabelle hat rechts ein Menü (**…**) mit diesen Aktionen:

| Aktion | Beschreibung |
| ------ | ------------ |
| **Testen** | Schickt eine Test-Nachricht an den gespeicherten Webhook. Ob sie angekommen ist, siehst Du in Deinem Ziel, z.B. im Discord-Kanal. |
| **Bearbeiten** | Öffnet den Dialog **Webhook bearbeiten**. Du kannst Name, Format, URL, Secret und Events ändern und den Webhook mit dem Schalter **Aktiv** aus- oder wieder einschalten. |
| **Löschen** | Löscht den Webhook nach einer Rückfrage. Dein Ziel erhält danach keine Nachrichten mehr. |

Aus Sicherheitsgründen zeigen wir eine gespeicherte URL nur gekürzt an. Lässt Du beim Bearbeiten die Felder **URL** oder **Secret** leer, bleiben die gespeicherten Werte erhalten.

> [!NOTE]
> Du kannst pro Stunde bis zu 20 Tests senden und bis zu 30 Mal Webhooks anlegen, ändern oder löschen.

## Signatur prüfen

Hast Du ein **Secret** hinterlegt, enthält jede Nachricht den Header `X-EmeraldHost-Signature` mit dem Wert `sha256=` gefolgt von einer HMAC-SHA256-Signatur. Wir berechnen sie über den unveränderten Inhalt (Body) der Nachricht mit Deinem Secret als Schlüssel. Berechne auf Deinem Server dieselbe Signatur und vergleiche beide Werte. Stimmen sie nicht überein, verwirf die Nachricht.

Zusätzlich nennt der Header `X-EmeraldHost-Event` das Ereignis, z.B. `ticket.new_reply`.

## Wenn Zustellungen fehlschlagen

Dein Ziel muss innerhalb von 10 Sekunden mit einem Statuscode aus dem Bereich `2xx` antworten. Weiterleitungen folgen wir nicht. Schlägt eine Zustellung fehl, versuchen wir es einige Male erneut.

> [!WARNING]
> Nach 10 fehlgeschlagenen Zustellversuchen in Folge deaktivieren wir den Webhook automatisch. Darüber informieren wir Dich mit einer Benachrichtigung. Prüfe Deine URL, öffne den Webhook über **Bearbeiten** und schalte **Aktiv** wieder ein. Dabei setzen wir den Fehlerzähler zurück.

> [!TIP]
> Welche Nachrichten Du zusätzlich per E-Mail oder im Dashboard bekommst, legst Du unter [Benachrichtigungen verwalten](/tutorials/general/account/manage-notifications) fest. Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
