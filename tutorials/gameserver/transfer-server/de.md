---
slug: "server-uebertragen"
language: "de"
title: "So überträgst Du Deinen Gameserver an ein anderes Team oder einen anderen Nutzer"
description: "Einen Gameserver in ein anderes Team verschieben, an einen anderen Nutzer übertragen und den Anzeigenamen ändern"
tags: []
date: "2026-10-20"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server übertragen"
sort: 22
related: ["gameserver/change-subdomain", "gameserver/use-instances", "gameserver/create-backup", "gameserver/set-up-scheduled-tasks", "general/teams/transfer-services"]
---

Über **Server übertragen** verschiebst Du Deinen Server in ein anderes Team oder übergibst ihn an einen anderen Nutzer. Das ist z.B. praktisch, wenn ein Mitspieler den Server künftig selbst verwalten soll.

## Server übertragen öffnen

1. **Aktionen öffnen**\
   Öffne die Verwaltung Deines Servers und klicke auf das Dropdown **Aktionen**.

2. **Server übertragen wählen**\
   Wähle **Server übertragen**. Im Dialog stehen Dir zwei Tabs zur Verfügung: **Team wechseln** und **Nutzer übertragen**.

   ![Geöffnetes Dropdown „Aktionen“ mit markiertem Eintrag „Server übertragen“](images/01-aktionen-server-uebertragen.webp)

## In ein anderes Team verschieben

1. **Team wechseln öffnen**\
   Wähle im Dialog den Tab **Team wechseln**.

   ![Dialog „Server übertragen“ mit den markierten Tabs „Team wechseln“ und „Nutzer übertragen“](images/02-server-uebertragen-tabs.webp)

2. **Ziel-Team wählen**\
   Wähle eines Deiner Teams als neues Ziel.

3. **Server verschieben**\
   Klicke auf **Jetzt verschieben**. Die Verschiebung erfolgt sofort.

> [!NOTE]
> Besitzt Du keine weiteren Teams, erscheint der Hinweis „Du besitzt keine weiteren Teams, in die dieser Server verschoben werden könnte.“ In diesem Fall nutzt Du den Tab **Nutzer übertragen**.

## An einen anderen Nutzer übertragen

1. **Nutzer übertragen öffnen**\
   Wähle im Dialog den Tab **Nutzer übertragen**.

2. **Empfänger eintragen**\
   Trag im Feld **Empfänger** den Benutzernamen oder die E-Mail-Adresse des neuen Inhabers ein.

   ![Dialog „Server übertragen“ im Tab „Nutzer übertragen“ mit dem Benutzernamen „luca“ im Feld „Empfänger“ (1) und dem markierten Button „Anfrage senden“ (2)](images/03-nutzer-uebertragen.webp)

3. **Anfrage senden**\
   Klicke auf **Anfrage senden**. Der Empfänger erhält eine Anfrage und hat 7 Tage Zeit, diese anzunehmen.

> [!IMPORTANT]
> Prüfe den Empfänger genau, bevor Du die Anfrage sendest. Nimmt er sie an, gehört der Server anschließend ihm.

> [!TIP]
> Erstelle vor der Übertragung ein Backup, damit Du einen gesicherten Stand Deines Servers hast. Wie das geht, erfährst Du unter [Backup erstellen](/tutorials/gameserver/create-backup).

## Anzeigenamen ändern

Der Anzeigename ist der Name Deines Servers in der Verwaltung. Der Servername, den Spieler im Spiel sehen, ändert sich dadurch nicht.

1. **Anzeigename ändern wählen**\
   Öffne das Dropdown **Aktionen** und wähle **Anzeigename ändern**.

2. **Neuen Namen eintragen**\
   Trag im Feld **Anzeigename** den neuen Namen ein.

3. **Speichern**\
   Klicke auf **Speichern**.

> [!TIP]
> Möchtest Du die Adresse ändern, über die Spieler Deinen Server erreichen, hilft Dir die Anleitung [Subdomain ändern](/tutorials/gameserver/change-subdomain).

Wie Übertragungen auch für Rootserver und TeamSpeak-Server funktionieren und wie der Empfänger sie annimmt, erklärt [Server übertragen](/tutorials/general/teams/transfer-services).
