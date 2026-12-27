---
slug: "spieler-verwalten"
language: "de"
title: "So verwaltest Du die Spieler auf Deinem Gameserver"
description: "Sehen, wer online ist, Spieler eintragen, kicken, bannen und Nachrichten senden, direkt in der Verwaltung Deines Gameservers"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-28"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spieler verwalten"
sort: 13
related: ["gameserver/minecraft/manage-players", "gameserver/steamid64-find-out", "gameserver/manage-worlds", "gameserver/use-console"]
---

Auf der Seite **Spieler** siehst Du, wer gerade auf Deinem Gameserver spielt, und verwaltest die Listen Deines Spiels, zum Beispiel Admins, Banns oder eine Allowlist. Du kannst Spieler kicken, bannen und allen eine Nachricht schicken, ohne Befehle in der Konsole tippen zu müssen.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 5:12](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=312s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

## Für welche Spiele es die Seite gibt

Die Spielerverwaltung richten wir für jedes Spiel einzeln ein. Ob es sie für Dein Spiel gibt, erkennst Du in der linken Seitenleiste Deiner Serververwaltung am Eintrag **Spieler**. Fehlt er, gibt es die Spielerverwaltung für Dein Spiel noch nicht oder Dir fehlt das passende Recht.

Wie viel die Seite kann, hängt vom Spiel ab:

- Bei manchen Spielen siehst Du nur, wer gerade online ist, oder sogar nur, wie viele Spieler online sind, weil das Spiel keine Namen liefert.
- Bei anderen bearbeitest Du zusätzlich die Listen des Spiels, z.B. Admins, Banns oder eine Allowlist. Eine Allowlist (früher oft Whitelist genannt) legt fest, wer überhaupt beitreten darf.
- Für Minecraft Java Edition und Hytale gibt es außerdem eine Detailseite pro Spieler mit weiteren Aktionen.

Die Seite zeigt Dir immer nur, was Dein Spiel unterstützt. Für viele Spiele gibt es zusätzlich eigene Anleitungen, z.B. [Spieler verwalten bei Minecraft](/tutorials/gameserver/minecraft/manage-players) oder die Anleitungen zum Kicken und Bannen und zum Eintragen von Admins in der Kategorie Deines Spiels, etwa [Spieler kicken und bannen bei Valheim](/tutorials/gameserver/valheim/kick-ban-players).

## Voraussetzungen

- Du brauchst im Team das Recht **Spieler verwalten**. Ohne dieses Recht siehst Du den Eintrag in der Seitenleiste nicht. Die Anzahl der Spieler online siehst Du in der Kopfzeile trotzdem.
- Kicken, Nachrichten und manche Änderungen gehen nur, solange Dein Server läuft.
- Ist Dein Server abgelaufen, leitet Dich die Verwaltung auf die **Übersicht** zurück.

Wie Du Rechte vergibst, erfährst Du unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).

## Seite öffnen

Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Spieler**. Alternativ klickst Du in der Kopfzeile auf das Symbol **Alle Spieler anzeigen**.

Oben findest Du je nach Spiel die Buttons **Spieler hinzufügen**, **Nachricht an alle** und **Spieler kicken** sowie Karten mit Zahlen, z.B. **Gerade online**. Darunter stehen die Tabs:

| Tab | Inhalt |
| --- | --- |
| **Online** | Wer gerade auf Deinem Server spielt. |
| Listen Deines Spiels | z.B. Admins, Banns oder Allowlist, je nach Spiel. |
| **Alle bekannten Spieler** | Alle, die schon einmal auf Deinem Server waren. |

Mit dem Suchfeld findest Du einen bestimmten Spieler. Jede Zeile hat rechts ein Menü (**…**) mit den Aktionen für diesen Spieler. Was gerade nicht geht, bleibt ausgegraut und nennt den Grund, z.B. „Geht nur, wenn Dein Server läuft.“

![Seite „Spieler“ eines Minecraft-Servers mit den Buttons „Nachricht an alle“ und „Spieler hinzufügen“ (1), den Tabs „Online“, „Allowlist“, „Operatoren“, „Gebannt“ und „Alle bekannten Spieler“ (2) und dem Menü (…) in der Zeile von Luca (3)](images/01-spielerseite.webp)

> [!NOTE]
> Steht bei den Spielern online **Nicht abrufbar**, antwortet die Serverabfrage nicht. Wer gerade spielt, sieht die Verwaltung dann nicht. Die Listen kannst Du trotzdem bearbeiten.

## Wann Änderungen wirken

Je nach Spiel und Zustand Deines Servers zeigt die Seite oben einen Hinweis, wie Deine Änderungen ankommen:

| Hinweis | Bedeutung |
| --- | --- |
| **Änderungen wirken sofort** | Jede Änderung geht als Befehl an die Konsole. |
| **Dein Server ist aus** | Änderungen werden direkt in die Dateien des Spiels geschrieben und gelten ab dem nächsten Start. |
| **Änderungen wirken nach dem nächsten Neustart** | Das Spiel liest seine Listen nur beim Start. Mit **Server neu starten** übernimmst Du sie sofort. |
| **Bearbeiten geht nur bei gestopptem Server** | Das Spiel schreibt seine Listen beim Beenden neu und würde Deine Änderungen überschreiben. Klicke zuerst auf **Server stoppen**. |
| **Spieler verwaltest Du in …** | Für Dein Spiel ist ein eigenes Web-Panel aktiv, z.B. txAdmin. Banns und Admins legst Du dann dort fest. |

### Spiele mit eigenem Web-Panel

Manche Spiele bringen ein eigenes Web-Panel mit, derzeit txAdmin bei FiveM. Ist es eingeschaltet, zeigt die Seite oben den Hinweis „Spieler verwaltest Du in txAdmin“ und darunter den Button **txAdmin öffnen**, der das Panel in einem neuen Tab öffnet. Die Seite blendet ihre Listen dann aus. Wer gerade online ist, siehst Du weiter hier. Solange die Einrichtung des Panels noch offen ist, steht darunter außerdem, wo Du die PIN für den ersten Login findest, mit dem Link **Zur Konsole**.

![Seite „Spieler“ eines FiveM-Servers mit dem Hinweis „Spieler verwaltest Du in txAdmin“ und dem markierten Button „txAdmin öffnen“](images/02-txadmin-hinweis.webp)

Wie Du txAdmin einschaltest und einrichtest, erklärt [txAdmin aktivieren](/tutorials/gameserver/fivem/enable-txadmin). Für Hytale gibt es eine eigene Detailseite pro Spieler, siehe [Spieler verwalten bei Hytale](/tutorials/gameserver/hytale/manage-players).

## Spieler hinzufügen

So trägst Du einen Spieler in eine Liste ein, z.B. als Admin oder auf die Allowlist.

1. **Dialog öffnen**\
   Klicke oben auf **Spieler hinzufügen**.

2. **Spieler angeben**\
   Trage im Feld **Spieler-ID** den Namen, die ID oder den Profil-Link des Spielers ein. Bei Minecraft Java Edition heißt das Feld **Minecraft-Name**, bei Minecraft Bedrock Edition **Gamertag**. Welche Angaben Dein Spiel versteht, steht direkt im Dialog. Die Verwaltung erkennt die Art der Eingabe selbst. Hilfe findest Du unter **Wo finde ich die ID?**.

3. **Liste wählen**\
   Wähle unter **Wohin?**, in welche Liste der Spieler kommt. Unter jeder Liste steht kurz, was sie bewirkt.

4. **Hinzufügen**\
   Klicke auf **Hinzufügen** bzw. den Button, der die Liste nennt.

   ![Dialog „Spieler hinzufügen“ mit „Finn“ im Feld „Minecraft-Name“ (1), der gewählten Liste „Allowlist“ unter „Wohin?“ (2) und dem Button „Zur Allowlist hinzufügen“ (3)](images/03-spieler-hinzufuegen.webp)

Viele Spiele erkennen Spieler an ihrer SteamID64 oder Epic Games ID. Wie Du sie findest, erfährst Du unter [SteamID64 herausfinden](/tutorials/gameserver/steamid64-find-out) und [Epic Games ID herausfinden](/tutorials/gameserver/epicgamesid-find-out).

> [!WARNING]
> Schaltest Du eine Allowlist ein, kommen nur noch eingetragene Spieler auf Deinen Server, auch Du selbst nicht, wenn Du fehlst. Ist sie an, aber leer, warnt Dich die Seite mit „So kann niemand beitreten, auch Du nicht.“ Trag Dich zuerst selbst ein.

## Allowlist ein- oder ausschalten

Hat Dein Spiel eine Allowlist, findest Du auf ihrer Karte einen Schalter mit dem Namen der Liste, z.B. „Allowlist aktiv“. Ist er an, steht darunter „Nur eingetragene Spieler“, ist er aus, „Jeder kann beitreten“.

## Spieler kicken

Ein Kick trennt den Spieler vom Server. Er kann sofort wieder beitreten. Für länger hilft nur ein Bann.

1. **Kicken wählen**\
   Klicke im Menü (**…**) des Spielers auf **Kicken** oder oben auf **Spieler kicken**.

   ![Geöffnetes Menü (…) des Spielers Luca mit markiertem Eintrag „Kicken“](images/04-menue-kicken.webp)

2. **Grund eintragen (optional)**\
   Den **Grund** sieht der Spieler beim Trennen.

3. **Bestätigen**\
   Klicke auf **Kicken**.

Kicken geht nur, solange Dein Server läuft.

## Spieler bannen und entbannen

1. **Bannen wählen**\
   Klicke im Menü (**…**) des Spielers auf **Bannen**.

2. **Grund eintragen (optional)**\
   Den **Grund** sieht der Spieler, wenn er beitreten will. Er darf höchstens 120 Zeichen lang sein.

3. **Dauer wählen (falls angeboten)**\
   Bietet der Dialog eine **Dauer** an, wählst Du dort, ob der Bann dauerhaft gilt oder nach einer Anzahl von Tagen endet. Kennt Dein Spiel selbst keine Zeitbanns, z.B. Minecraft, hebt die Verwaltung den Bann zum Ende automatisch auf.

4. **Weitere Optionen prüfen**\
   Ist der Spieler gerade online, trennt ihn der Bann sofort. Bei manchen Spielen kannst Du mit **IP-Adresse mit bannen** zusätzlich seine IP-Adresse sperren. Dann kommen auch weitere Konten vom selben Anschluss nicht mehr auf den Server.

   ![Dialog „Jonas bannen“ mit „Griefing“ im Feld „Grund“ (1), der gewählten Dauer „7 Tage“ (2), dem Schalter „IP-Adresse mit bannen“ (3) und dem Button „Für 7 Tage bannen“](images/05-spieler-bannen.webp)

5. **Bestätigen**\
   Klicke auf **Bannen**, **Dauerhaft bannen** oder bei einem Zeitbann auf **Für … Tage bannen**.

Einen Bann hebst Du jederzeit wieder auf: Öffne die Liste der Banns, klicke im Menü (**…**) des Spielers auf **Entbannen** und dann auf **Bann aufheben**. Ist bei Deinem Spiel eine Allowlist an, wähle im Dialog zusätzlich „Wieder auf die Allowlist setzen“ (der Dialog nennt dabei den Namen der Liste Deines Spiels), sonst kommt der Spieler trotzdem nicht rein.

## Nachricht an alle senden

1. **Dialog öffnen**\
   Klicke oben auf **Nachricht an alle**. Einem einzelnen Spieler schreibst Du über **Nachricht senden** in seinem Menü (**…**).

2. **Nachricht schreiben**\
   Trage Deine Nachricht ein, z.B. „Neustart in 5 Minuten“. Sie darf höchstens 200 Zeichen lang sein und nicht mit einem Schrägstrich (/) beginnen. Erlaubt sind Buchstaben, Zahlen, Leerzeichen und `. , ! ? : - ( )`.

3. **Senden**\
   Klicke auf **Senden**. Alle Spieler, die gerade online sind, sehen die Nachricht im Chat.

## Weitere Aktionen je nach Spiel

Im Menü (**…**) eines Spielers findest Du je nach Spiel weitere Einträge:

| Aktion | Was sie bewirkt |
| --- | --- |
| **Details** | Öffnet die Detailseite des Spielers (Minecraft Java Edition und Hytale). |
| **Op geben** / **Op entziehen** | Gibt einem Minecraft-Spieler Operator-Rechte oder nimmt sie ihm. |
| **Op-Level ändern** | Ändert bei Minecraft, welche Befehle ein Operator nutzen darf. |
| **Spielmodus ändern** | Stellt den Spielmodus des Spielers um, solange Dein Server läuft. |
| Eintragen und Entfernen | Nimmt den Spieler in eine Liste Deines Spiels auf oder entfernt ihn daraus. |

Wie die Spielerverwaltung bei Minecraft im Detail funktioniert, erklärt [Spieler verwalten bei Minecraft](/tutorials/gameserver/minecraft/manage-players). Wenn etwas nicht klappt, öffne im Dashboard ein [Support-Ticket](/tutorials/general/create-support-ticket).
