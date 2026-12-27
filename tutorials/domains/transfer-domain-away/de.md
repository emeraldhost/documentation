---
slug: "domain-zu-anderem-anbieter-umziehen"
language: "de"
title: "So ziehst Du Deine Domain zu einem anderen Anbieter um"
description: "Den Auth-Code Deiner Domain abrufen, vorher Transfer-Sperre und DNSSEC prüfen und den Umzug beim neuen Anbieter starten"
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
short_title: "Domain umziehen"
sort: 13
related: ["domains/change-nameservers-and-dnssec", "domains/transfer-domain-to-another-team", "domains/transfer-domain-to-emeraldhost", "domains/understand-domain-status"]
---

Möchtest Du Deine Domain bei einem anderen Domainanbieter weiterführen, brauchst Du den **Auth-Code**. Das ist ein Transfer-Code, mit dem Du beim neuen Anbieter nachweist, dass Du die Domain umziehen darfst. Du findest ihn in der Verwaltung Deiner Domain in der Box **Transfer**.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 1:38](https://www.youtube.com/watch?v=vB7jXxc9GpE&t=98s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=vB7jXxc9GpE

> [!NOTE]
> Soll die Domain bei EmeraldHost bleiben und nur in ein anderes Team oder zu einem anderen Nutzer wechseln, brauchst Du keinen Auth-Code. Nutze dafür die Anleitung [Domain an ein anderes Team oder einen anderen Nutzer übertragen](/tutorials/domains/transfer-domain-to-another-team).

## Vor dem Umzug prüfen

![Box „Transfer“ mit der Transfer-Sperre „Inaktiv“ (1) und dem Button „Auth-Code abrufen“ (2)](images/01-transfer-box.webp)

Öffne im Dashboard den Tab **Domain**, klicke auf Deine Domain und sieh Dir in der **Übersicht** die Box **Transfer** an. Prüfe vor dem Umzug diese Punkte:

| Punkt | Was Du prüfst |
| --- | --- |
| Status | Die Domain muss aktiv sein. Ist sie abgelaufen, in der Wiederherstellung oder gesperrt, lässt sich der Auth-Code nicht abrufen. Eine abgelaufene Domain stellst Du zuerst wieder her. |
| Transfer-Sperre | Unter **Transfer-Sperre** muss **Inaktiv** stehen, dann kann die Domain zu einem anderen Anbieter transferiert werden. Du kannst die Sperre nicht selbst umschalten. Steht sie auf **Aktiv**, wende Dich an den Support. |
| DNSSEC | Ist DNSSEC aktiv, zeigt die Box einen Hinweis. Schalte DNSSEC vor dem Transfer ab und beim neuen Anbieter danach wieder ein, sonst kann die Domain zwischenzeitlich nicht aufgelöst werden. |
| Berechtigung | Den Auth-Code kann nur der Team-Inhaber abrufen. Dafür steht die Berechtigung **Auth-Code für Anbieterwechsel abrufen**. Ohne sie siehst Du den Button nicht. |

Wie Du DNSSEC abschaltest, erfährst Du unter [Nameserver ändern und DNSSEC einrichten](/tutorials/domains/change-nameservers-and-dnssec). Kläre außerdem mit Deinem neuen Anbieter, welche Nameserver und DNS-Einträge Deine Domain dort bekommt, damit Deine Website und Deine E-Mails nach dem Umzug weiter funktionieren.

## Auth-Code abrufen

1. **Transfer-Box öffnen**\
   Öffne die Verwaltung Deiner Domain und gehe in der **Übersicht** zur Box **Transfer**.

2. **Code abrufen**\
   Klicke auf **Auth-Code abrufen**. Der Code erscheint zunächst verdeckt.

3. **Code anzeigen oder kopieren**\
   Über das Augen-Symbol blendest Du den Code ein, über das Kopieren-Symbol daneben kopierst Du ihn.

   ![Box „Transfer“ mit dem abgerufenen, eingeblendeten Auth-Code und den markierten Symbolen zum Aus- und Einblenden und zum Kopieren (1)](images/02-auth-code-anzeigen.webp)

> [!WARNING]
> Jeder Abruf erstellt bei der Registry einen neuen Auth-Code. Ein zuvor abgerufener Code ist damit ungültig. Du bekommst dazu jedes Mal die Benachrichtigung „Neuer Transfer-Code erstellt“. Rufe den Code deshalb erst ab, wenn Du den Umzug starten willst, und nutze immer den zuletzt abgerufenen. Pro Stunde kannst Du den Code höchstens drei Mal abrufen.

> [!CAUTION]
> Mit dem Auth-Code kann die Domain umziehen. Teile ihn nur mit vertrauenswürdigen Personen. Bekommst Du die Benachrichtigung über einen neuen Transfer-Code, ohne ihn selbst abgerufen zu haben, wende Dich sofort an den Support.

## Umzug beim neuen Anbieter starten

Die Box **Transfer** fasst den Ablauf in drei Schritten zusammen:

1. **Auth-Code abrufen und kopieren**\
   Wie oben beschrieben.

2. **Transfer beim neuen Anbieter starten**\
   Starte den Transfer bei Deinem neuen Anbieter und gib dort den Auth-Code ein.

3. **Transfer freigeben**\
   Gib den Transfer in der Bestätigungs-E-Mail frei.

## Nach dem Umzug

Sobald die Domain bei Deinem neuen Anbieter angekommen ist, bekommst Du die Benachrichtigung „Domain wegtransferiert“. Die Domain hat dann den Status **Wegtransferiert** und ihre Verwaltung ist im Dashboard nicht mehr erreichbar.

> [!TIP]
> Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket) und nenne die betroffene Domain, z.B. `emerald.game`.
