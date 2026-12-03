---
slug: "spawn-schutz-aendern"
language: "de"
title: "So änderst Du den Spawnschutz auf einem Minecraft Java Edition Server"
description: "Den Spawnschutz eines Minecraft Java Edition Servers im Config-Editor einstellen oder ausschalten"
tags: []
date: "2026-02-04"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spawnschutz ändern"
sort: 27
related: ["gameserver/use-config-editor", "gameserver/minecraft/grant-op-rights", "gameserver/minecraft/change-world-border", "gameserver/minecraft/change-difficulty"]
---

Der **Spawnschutz** legt fest, in welchem Bereich rund um den Spawn nur OPs bauen dürfen. Du stellst ihn im **Config-Editor** Deines Minecraft Java Edition Servers ein und schaltest ihn mit dem Wert `0` aus.

> [!NOTE]
> Bist Du nicht Inhaber des Teams, brauchst Du in Deiner Rolle das Recht **Config-Editor**.

## Spawnschutz einstellen

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Minecraft-Servers und klicke in der linken Seitenleiste unter **Verwaltung** auf **Config-Editor**.

2. **Einstellung finden**\
   Klicke links unter **Einstellungen** auf die Kategorie **Welt** oder suche im Suchfeld nach „Spawnschutz“.

3. **Wert eintragen**\
   Trage bei **Spawnschutz** die gewünschte Anzahl an Blöcken ein. Direkt unter dem Namen steht „Rund um den Spawn bauen nur OPs. 0 schaltet den Schutz aus.“, unter dem Eingabefeld der Standardwert „Standard: 16“.

   ![Config-Editor, Suche „Spawnschutz“, Karte „Welt“: das Feld „Spawnschutz“ mit dem Wert 32 ist markiert](images/01-spawnschutz.webp)

4. **Prüfen und speichern**\
   Sobald Du einen Wert geändert hast, erscheint die Leiste **Ungespeicherte Änderungen**. Klicke dort auf **Prüfen und speichern**.

5. **Speichern bestätigen**\
   Ist Dein Server gestoppt, wird die Änderung sofort gespeichert. Die Meldung „Die neuen Werte gelten beim nächsten Start.“ bestätigt das.

   Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**. Wähle unter **Beim Speichern**:

   - **Neu starten**: Wir stoppen den Server, speichern und starten ihn sofort wieder. Bestätige mit **Stoppen, speichern und starten**.
   - **Gestoppt lassen**: Wir stoppen den Server und speichern. Er bleibt danach aus, bis Du ihn startest. Bestätige mit **Stoppen und speichern**.

   **Ohne Neustart** kannst Du beim Spawnschutz nicht wählen, weil der Server die Datei mit dieser Einstellung beim Stoppen überschreibt.

   ![Dialog „Änderungen speichern“ mit der Änderung am Spawnschutz, „Beim Speichern“ mit der gewählten Option „Neu starten“ (1) und der Button „Stoppen, speichern und starten“ (2)](images/02-aenderungen-speichern.webp)

## Erlaubte Werte

| Wert | Wirkung |
| ---- | ------- |
| `0` | Spawnschutz aus |
| `16` | Standardwert |
| `1` bis `1000` | Radius des geschützten Quadrats um den Spawn in Blöcken |

> [!NOTE]
> Der Spawnschutz wirkt erst, wenn mindestens ein Spieler OP ist. Solange niemand OP-Rechte hat, können alle Spieler am Spawn bauen.

Der Config-Editor zeigt als Bereich „0 bis 64“ an, und die Schaltflächen zum Erhöhen und Verringern bleiben in diesem Bereich. Werte bis `1000` kannst Du trotzdem eintragen. Liegt der Wert über `64`, weist Dich der Hinweis „Liegt außerhalb von 0 bis 64. Der Wert bleibt gültig.“ darauf hin.

## Spawnschutz in der server.properties

Der Spawnschutz steht in der Datei `server.properties` unter dem Schlüssel `spawn-protection`. Im **Expertenmodus** des Config-Editors siehst Du diesen Schlüssel neben dem Namen der Einstellung.

> [!IMPORTANT]
> Bearbeitest Du `server.properties` lieber selbst über den [Datei-Browser](/tutorials/gameserver/use-file-browser) oder per [SFTP](/tutorials/gameserver/establish-sftp-connection), stoppe Deinen Server vorher. Der Server überschreibt die Datei beim Stoppen, eine Änderung am laufenden Server geht dabei verloren. Außerdem schreibt Minecraft die Datei beim Start neu und sortiert sie, eigene Kommentare gehen dabei verloren.

> [!TIP]
> Wer am Spawn trotz Spawnschutz bauen soll, braucht OP-Rechte. Wie Du sie vergibst, erfährst Du in [OP-Rechte vergeben](/tutorials/gameserver/minecraft/grant-op-rights). Mehr zum Config-Editor findest Du in [Config-Editor nutzen](/tutorials/gameserver/use-config-editor).

Wenn etwas nicht klappt, öffne im Dashboard ein Support-Ticket.
