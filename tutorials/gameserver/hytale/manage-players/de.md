---
slug: "spieler-verwalten"
language: "de"
title: "So verwaltest Du Spieler auf Deinem Hytale-Server"
description: "Whitelist, Bann, Operator, Spielmodus, Leben und Ausdauer Deiner Hytale-Spieler direkt im Dashboard verwalten"
tags: []
date: "2026-12-01"
visibility: "public"
cta: "gameserver"
product_keys: ["hytale"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spieler verwalten"
sort: 7
related: ["gameserver/manage-players", "gameserver/hytale/kick-ban-players", "gameserver/hytale/add-admin", "gameserver/hytale/enable-whitelist"]
---

Für jeden Spieler Deines Hytale-Servers gibt es in der Verwaltung eine eigene **Detailseite**. Dort siehst Du Name, UUID, Leben und Ausdauer aus der Spielerdatei und setzt Whitelist, Bann und Operator mit einem Schalter, ohne Befehle in der Konsole zu tippen.

## Voraussetzungen

- Du brauchst im Team das Recht **Spieler verwalten**.
- Kicken, Spielmodus, Leben und Ausdauer gehen nur, solange Dein Server läuft.

Wie Du Rechte vergibst, erfährst Du unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions). Die Spielerliste selbst erklärt [Spieler verwalten](/tutorials/gameserver/manage-players).

## Detailseite öffnen

1. **Spieler öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Spieler**.

2. **Details wählen**\
   Klicke in der Zeile des Spielers rechts auf das Menü (**…**) und dann auf **Details**.

Mit **Spieler** oben links kommst Du zurück zur Liste.

## Was Du oben siehst

Im Kopf der Seite stehen der Name des Spielers und Abzeichen wie **Whitelist**, **Gebannt** oder **Operator**. Ein weiteres Abzeichen zeigt, wann Hytale die Spielerdatei zuletzt gespeichert hat („Zuletzt gespeichert …“), oder **Keine Spielerdatei**.

Unter **UUID** steht die UUID des Spielers mit einem Button zum Kopieren. Steht dort **Noch unbekannt**, kennt die Verwaltung nur den Namen. Die UUID steht in der Spielerdatei, sobald der Spieler einmal auf Deinem Server war.

Je nach Zustand Deines Servers zeigt die Seite oben zusätzlich einen Hinweis:

| Hinweis | Bedeutung |
| --- | --- |
| **Dein Server ist aus** | Whitelist, Bann und Operator werden direkt in die Dateien geschrieben und gelten ab dem nächsten Start. Kicken, Spielmodus, Leben und Ausdauer gehen nur, wenn Dein Server läuft. |
| **Noch keine Spielerdatei** | Die Datei entsteht, sobald der Spieler einmal auf Deinem Server war und Hytale gespeichert hat. Bis dahin gibt es keine Werte und keine Aktionen per Name. |

## Whitelist, Bann und Operator setzen

In der Karte **Kontrolle** findest Du drei Schalter:

| Schalter | Was er bewirkt |
| --- | --- |
| **Auf der Whitelist** | Trägt den Spieler auf die Whitelist ein oder nimmt ihn heraus. |
| **Gebannt** | Bannt den Spieler dauerhaft oder hebt den Bann auf. Ein gebannter Spieler kommt auch über die Whitelist nicht mehr auf den Server. |
| **Operator** | Gibt dem Spieler Operator-Rechte oder entzieht sie ihm. |

Unter der Karte steht, wie Deine Änderungen ankommen:

- Läuft Dein Server, steht dort „Wirkt sofort per Konsole. Wir setzen alles per UUID.“ Jeder Schalter schickt dann einen Befehl an die Konsole.
- Ist Dein Server aus, steht dort „Dein Server ist aus, wir schreiben direkt in die Dateien.“ Die Änderung gilt ab dem nächsten Start.

Die Verwaltung setzt alle drei Rechte nur per UUID, weil Hytale Namen über ihren Anfang auflöst. Kennt sie die UUID noch nicht, zeigt die Karte „UUID noch unbekannt“ und die Schalter bleiben ausgegraut, bis der Spieler einmal auf Deinem Server war.

### Spieler bannen

1. **Schalter einschalten**\
   Schalte **Gebannt** ein. Es öffnet sich der Dialog zum Bannen.

2. **Grund eintragen (optional)**\
   Unter **Grund (optional)** trägst Du ein, was der Spieler beim nächsten Verbindungsversuch sieht. Der Grund darf höchstens 120 Zeichen lang sein. Erlaubt sind Buchstaben, Zahlen, Leerzeichen und `. , ! ? _ -`.

3. **Bestätigen**\
   Klicke auf **Bannen**.

> [!NOTE]
> **Bann per UUID**\
> Ist Dein Server nicht bei Hytale angemeldet, greift der Bann per UUID erst, wenn Du ihn bei gestopptem Server einträgst. Stoppe Deinen Server in diesem Fall vor dem Bannen.

Den Bann hebst Du auf, indem Du **Gebannt** wieder ausschaltest.

## Spieler kicken und Spielmodus ändern

Im Kopf der Seite findest Du den Button **Kicken** und die Auswahl **Spielmodus** mit **Abenteuer** und **Kreativ**. Beides geht nur, solange Dein Server läuft und die Verwaltung den vollen Namen des Spielers aus seiner Spielerdatei kennt.

1. **Aktion wählen**\
   Klicke auf **Kicken** oder wähle unter **Spielmodus** den neuen Modus.

2. **Online bestätigen**\
   Setze im Dialog den Haken bei **Der Spieler muss online sein**. Ohne diesen Haken lässt sich die Aktion nicht bestätigen.

3. **Bestätigen**\
   Klicke auf **Kicken** bzw. **Ändern**.

Ein Kick trennt den Spieler vom Server, er kann sofort wieder beitreten. Für länger hilft nur ein Bann.

> [!WARNING]
> Bei Hytale sieht die Verwaltung nicht, wer gerade online ist. Die Befehle gehen mit dem Namen an die Konsole. Ist der Spieler nicht online, trifft der Befehl einen anderen Spieler, dessen Name gleich beginnt.

## Leben und Ausdauer

Die Karte **Status** zeigt **Leben** und **Ausdauer** als Balken. Die Werte stammen aus der Spielerdatei im Ordner `universe/players`. Hytale speichert die Datei regelmäßig und wenn der Spieler geht. Live sieht die Verwaltung die Werte nicht.

Neben den Balken findest Du diese Buttons:

| Button | Was er bewirkt |
| --- | --- |
| **Töten** | Der Spieler stirbt sofort und erscheint am Spawnpunkt wieder. |
| **Heilen** | Setzt das Leben auf das Maximum. |
| **Leeren** | Setzt die Ausdauer auf null. |
| **Auffüllen** | Setzt die Ausdauer auf das Maximum. |

Auch hier bestätigst Du im Dialog **Der Spieler muss online sein**. Die Buttons gehen nur, solange Dein Server läuft. Gibt es für den Spieler noch keine Spielerdatei, zeigt die Karte **Keine Spielerdatei** und es gibt keine Werte.

Wie Du Spieler über die Konsole kickst und bannst, erklärt [Spieler kicken und bannen](/tutorials/gameserver/hytale/kick-ban-players). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
