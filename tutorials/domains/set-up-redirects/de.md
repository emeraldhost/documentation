---
slug: "weiterleitungen-einrichten"
language: "de"
title: "So richtest Du Weiterleitungen für Deine Domain ein"
description: "Deine Domain oder eine Subdomain direkt oder eingebettet (iframe) auf eine andere Website weiterleiten, ändern und löschen"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
cta: "domain"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Weiterleitungen einrichten"
sort: 7
related: ["domains/manage-dns-records", "domains/connect-server-to-domain", "domains/understand-domain-status"]
---

Mit einer **Weiterleitung** schickst Du Besucher Deiner Domain automatisch auf eine andere Website. Tippt jemand z.B. `emerald.game` in den Browser, landet er auf Deinem Discord-Server, Deinem Shop oder Deiner Seite bei einem anderen Anbieter. Du brauchst dafür keinen eigenen Webserver.

> [!IMPORTANT]
> Eine Weiterleitung funktioniert nur, wenn Deine Adresse über `http://` aufgerufen wird, also z.B. `http://emerald.game` oder einfach `emerald.game` ohne Vorsatz. Ein Aufruf über `https://emerald.game` wird nicht unterstützt, dabei kommt keine Verbindung zustande. Gib Links zu Deiner Weiterleitung deshalb ohne `https://` weiter. Die Ziel-URL selbst darf ganz normal mit `https://` beginnen.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 2:58](https://www.youtube.com/watch?v=vB7jXxc9GpE&t=178s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=vB7jXxc9GpE

## Voraussetzungen

- Das Teamrecht **Weiterleitungen**.
- Deine Domain ist nicht abgelaufen, nicht in der Wiederherstellung und nicht gesperrt.
- Deine Domain nutzt unsere Nameserver (in der **Übersicht** steht in der Box **Nameserver** dann **Standard-Nameserver aktiv**).

## Weiterleitungen öffnen

Die Seite erreichst Du auf zwei Wegen:

- Öffne die Verwaltung Deiner Domain und klicke in der linken Seitenleiste auf **Weiterleitungen**.
- Öffne in der Verwaltung das Dropdown **Aktionen** und wähle **Weiterleitungen**.

Oben auf der Seite steht der Hinweis, dass Weiterleitungen über eine bestimmte IP-Adresse geleitet werden, dass ein A-Record automatisch erstellt wird und dass Weiterleitungen nur beim Aufruf über `http://` funktionieren. Die Tabelle darunter zeigt Deine Weiterleitungen mit **Name**, **Art** und **Ziel-URL**. Über **Weiterleitungen suchen...** filterst Du die Liste.

## Die beiden Arten

| Art | Was passiert |
| --- | --- |
| **Direkte Weiterleitung** | Der Browser wird auf die Ziel-URL geschickt. In der Adresszeile steht danach die Ziel-URL. |
| **Eingebettet (iframe)** | Die Zielseite wird in einem Rahmen (iframe) angezeigt. In der Adresszeile bleibt Deine Domain stehen. |

> [!TIP]
> Viele Websites erlauben nicht, dass sie in einem fremden Rahmen angezeigt werden. Bleibt die Seite bei **Eingebettet (iframe)** leer, nutze **Direkte Weiterleitung**.

## Weiterleitung erstellen

1. **Dialog öffnen**\
   Klicke oben rechts auf **Weiterleitung erstellen**. Hast Du noch keine Weiterleitung, findest Du den Button in der Mitte der leeren Liste. Es öffnet sich der Dialog **Weiterleitung erstellen**.

   ![Leere Liste der Weiterleitungen mit markiertem Button „Weiterleitung erstellen“ in der Mitte](images/01-weiterleitung-erstellen-button.webp)

2. **Namen eintragen**\
   Trag unter **Name** ein, welche Adresse weiterleiten soll: `@` für die Domain selbst (`emerald.game`) oder z.B. `www` für `www.emerald.game`.

   ![Dialog „Weiterleitung erstellen“ mit Name „@“ (1), der vorausgewählten Art „Direkte Weiterleitung“ und der Ziel-URL https://emeraldhost.de/shop (2)](images/02-weiterleitung-dialog.webp)

3. **Art wählen**\
   Wähle unter **Art der Weiterleitung** zwischen **Direkte Weiterleitung** und **Eingebettet (iframe)**. Vorausgewählt ist **Direkte Weiterleitung**.

4. **Ziel eintragen**\
   Trag unter **Ziel-URL** die vollständige Adresse ein, auf die weitergeleitet werden soll, inklusive `https://`, z.B. `https://emeraldhost.de/shop`. Die Ziel-URL darf höchstens 255 Zeichen lang sein. Darunter steht der Hinweis: „Die Weiterleitung funktioniert nur beim Aufruf Deiner Adresse über http://. Ein Aufruf über https:// wird nicht unterstützt, auch wenn die Ziel-URL mit https:// beginnt.“

5. **Weiterleitung speichern**\
   Klicke auf **Erstellen**. Es erscheint die Meldung „Weiterleitung erstellt. Der A-Record wurde automatisch angelegt.“

Die Weiterleitung legt unter **DNS-Einträge** automatisch einen A-Eintrag für denselben Namen an. Dort erkennst Du ihn an **Weiterleitung (Auto-verwaltet)** in der Spalte **Verbunden mit**.

> [!IMPORTANT]
> Für jeden Namen gibt es nur eine Weiterleitung, und sie belegt diesen Namen. Gibt es unter dem Namen schon einen A-, AAAA-, CNAME- oder ALIAS-Eintrag, z.B. weil Du dort einen Server verbunden hast, wird die Weiterleitung abgelehnt: „Für diese Subdomain existiert bereits ein A-Eintrag. Bitte lösche ihn zuerst oder wähle eine andere Subdomain.“ Umgekehrt kannst Du auf einem Namen mit Weiterleitung keinen solchen Eintrag anlegen.

> [!TIP]
> Willst Du `emerald.game` und `www.emerald.game` weiterleiten, lege zwei Weiterleitungen an: eine mit dem Namen `@` und eine mit dem Namen `www`.

## Weiterleitung bearbeiten

1. **Weiterleitung öffnen**\
   Klicke in der Tabelle auf die Zeile der Weiterleitung oder öffne rechts das Menü (**…**) und wähle **Bearbeiten**. Es öffnet sich der Dialog **Weiterleitung bearbeiten**.

   ![Liste der Weiterleitungen mit „@“ als „Direkte Weiterleitung“ auf https://emeraldhost.de/shop und „www“ als „Eingebettet (iframe)“, geöffnetem Menü und markiertem Eintrag „Bearbeiten“](images/03-weiterleitung-bearbeiten-menue.webp)

2. **Art oder Ziel ändern**\
   Ändere die **Art der Weiterleitung** oder die **Ziel-URL**. Den Namen kannst Du nicht ändern. Brauchst Du einen anderen Namen, lösche die Weiterleitung und lege eine neue an.

3. **Änderung speichern**\
   Klicke auf **Aktualisieren**. Es erscheint die Meldung „Weiterleitung aktualisiert.“

## Weiterleitung löschen

1. **Menü öffnen**\
   Öffne in der Zeile der Weiterleitung das Menü (**…**) und wähle **Löschen**.

2. **Löschen bestätigen**\
   Der Dialog **Weiterleitung löschen** fragt, ob Du die Weiterleitung wirklich dauerhaft löschen möchtest. Klicke auf **Löschen**, um sie zu entfernen, oder auf **Abbrechen**.

> [!WARNING]
> Das Löschen kann nicht rückgängig gemacht werden. Der zugehörige A-Record wird dabei automatisch mit gelöscht. Danach führt die Adresse nirgendwohin, bis Du eine neue Weiterleitung oder einen neuen DNS-Eintrag anlegst.

## Wenn die Weiterleitung nicht klappt

- Aufruf über `https://` funktioniert nicht\
  Öffnest Du Deine Adresse mit `https://` davor, z.B. `https://emerald.game`, kommt keine Verbindung zustande. Das ist kein Fehler Deiner Einstellungen: Weiterleitungen funktionieren nur beim Aufruf über `http://`. Ruf die Adresse mit `http://` oder ganz ohne Vorsatz auf und gib sie auch so weiter.
- Die eingebettete Seite bleibt leer\
  Die Zielseite erlaubt nicht, dass sie in einem fremden Rahmen angezeigt wird. Nutze statt **Eingebettet (iframe)** die **Direkte Weiterleitung**.

## Nächste Schritte

- [DNS-Einträge verwalten](/tutorials/domains/manage-dns-records)
- [Server mit Deiner Domain verbinden](/tutorials/domains/connect-server-to-domain)

Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
