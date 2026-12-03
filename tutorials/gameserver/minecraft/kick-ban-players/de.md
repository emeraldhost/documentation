---
slug: "spieler-kicken-bannen"
language: "de"
title: "So kickst und bannst Du Spieler auf Deinem Minecraft Java Edition Server"
description: "Spieler auf einem Minecraft Java Edition Server kicken und bannen"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Spieler kicken & bannen"
sort: 18
related: ["gameserver/minecraft/manage-players", "gameserver/minecraft/grant-op-rights", "gameserver/minecraft/enable-whitelist", "gameserver/minecraft/use-tp-command"]
---

Du kannst Spieler direkt im Dashboard kicken oder bannen. Alternativ geht das als Operator auch per Befehl im Ingame-Chat oder in der Serverkonsole (ohne `/`).

## Spieler im Dashboard kicken und bannen (empfohlen)

Auf der Seite **Spieler** in der Verwaltung Deines Servers kickst und bannst Du Spieler ohne Befehle. Läuft Dein Server, geht jede Änderung sofort als Befehl an die Konsole. Ist er aus, schreiben wir sie direkt in die Dateien, sie gilt dann ab dem nächsten Start.

1. **Spieler-Seite öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Spieler**.

2. **Spieler kicken oder bannen**\
   Öffne in der Spielerliste das Menü **…** am Ende der Zeile und wähle **Kicken** oder **Bannen**. Alternativ findest Du beide Buttons oben auf der Detailseite des Spielers. Kicken geht nur, solange Dein Server läuft und der Spieler online ist. Beim Kicken gibst Du optional einen **Grund** an, den der Spieler beim Trennen sieht, und bestätigst mit **Kicken**. Der Spieler kann danach sofort wieder beitreten.

   ![Spielerliste mit dem geöffneten Menü von Jonas, die Einträge „Kicken“ und „Bannen“ sind markiert](images/01-spieler-menue.webp)

   ![Dialog „Jonas kicken“ mit dem Grund „Bitte neu verbinden“ (1) und dem Button „Kicken“ (2)](images/02-kicken.webp)

3. **Bann festlegen**\
   Im Dialog zum Bannen gibst Du optional einen **Grund** mit höchstens 120 Zeichen an. Erlaubt sind Buchstaben, Zahlen, Leerzeichen und `. , ! ? _ -`. Den Grund sieht der Spieler, wenn er beitreten will. Ist der Spieler gerade online, trennt ihn der Bann sofort vom Server, ein extra Kick ist nicht nötig.

   Bannst Du über die Spielerliste am Computer, wählst Du zusätzlich die **Dauer**: **Dauerhaft**, **1 Tag**, **7 Tage** oder **Eigene** mit einer **Anzahl Tage** von 1 bis 365. Der Button heißt dann z.B. **Dauerhaft bannen** oder **Für 7 Tage bannen**. Minecraft selbst kennt keine Zeitbanns, darum heben wir einen befristeten Bann am Ende automatisch auf. Auf dem Handy und auf der Detailseite gibt es keine Dauer, der Bann gilt dort dauerhaft.

4. **IP-Adresse mit bannen (optional)**\
   Mit dem Schalter **IP-Adresse mit bannen** (auf dem Handy und auf der Detailseite **Auch die IP-Adresse bannen**) sperrst Du zusätzlich die IP-Adresse des Spielers. Damit kommen auch weitere Konten aus diesem Netz nicht mehr rein. Am Computer geht das in der Spielerliste für einen Spieler, der gerade online ist, während Dein Server läuft, oder mit der letzten IP-Adresse, die die Konsole für ihn gezeigt hat. Auf dem Handy und auf der Detailseite erscheint der Schalter nur, wenn der Spieler gerade online ist. Die IP-Sperre gilt dauerhaft, auch neben einem befristeten Bann.

   ![Dialog „Jonas bannen“ mit dem Grund „Griefing am Spawn“ (1), der Dauer „7 Tage“ (2) und dem Schalter „IP-Adresse mit bannen“ (3)](images/03-bannen.webp)

5. **Spieler vorab bannen (optional)**\
   Auch Spieler, die noch nie auf Deinem Server waren, kannst Du bannen: Klicke auf **Spieler hinzufügen**, gib den **Minecraft-Name** ein, wähle unter **Wohin?** die Option **Bannen** und gib bei Bedarf im Feld **Grund** einen Grund mit höchstens 120 Zeichen an. Diesen sieht der Spieler, wenn er beitreten will. Klicke anschließend auf **Bannen**. Auf dem Handy heißt das Feld **Name oder UUID**, Du wählst unter **Auf welche Liste** die Option **Gebannt** und tippst auf **Hinzufügen**. Einen Grund gibst Du dort nicht an.

   ![Dialog „Spieler hinzufügen“ mit dem Minecraft-Namen Finn (1), unter „Wohin?“ ist „Bannen“ gewählt (2), das Feld „Grund“ (3)](images/04-vorab-bannen.webp)

Gebannte Spieler kommen nicht mehr auf den Server, auch nicht über die Allowlist. Im Tab **Gebannt** siehst Du alle gebannten Spieler. Einen Bann hebst Du über **Entbannen** wieder auf, am Computer im Menü **…** am Ende der Zeile. Im folgenden Dialog bestätigst Du mit **Bann aufheben**. Steht der Spieler nicht auf der Allowlist, bietet der Dialog den Schalter **Wieder auf die Allowlist setzen** an. Ist Deine Allowlist an, aktiviere ihn, sonst kommt der Spieler trotzdem nicht rein. Eine IP-Sperre wird dabei nicht mit aufgehoben, dafür nutzt Du den Befehl `pardon-ip` (siehe unten). Mehr zur Seite findest Du unter [Spieler verwalten](/tutorials/gameserver/minecraft/manage-players).

![Dialog „Bann von Finn aufheben“ mit dem Schalter „Wieder auf die Allowlist setzen“ (1) und dem Button „Bann aufheben“ (2)](images/05-bann-aufheben.webp)

## Spieler per Befehl kicken und bannen

> [!NOTE]
> Du benötigst OP-Rechte, um diese Befehle nutzen zu können. Siehe [OP-Rechte vergeben](/tutorials/gameserver/minecraft/grant-op-rights).

### Spieler kicken

```text
/kick <Name> [Grund]
```

Der Spieler wird vom Server entfernt, kann aber erneut beitreten.

### Spieler bannen

```text
/ban <Name> [Grund]
```

Der Spieler wird dauerhaft vom Server ausgeschlossen.

### Spieler per IP bannen

```text
/ban-ip <IP>
```

Die angegebene IP-Adresse wird dauerhaft vom Server ausgeschlossen.

### Spieler entbannen

```text
/pardon <Name>
```

Der Ban des Spielers wird aufgehoben.

### IP-Ban aufheben

```text
/pardon-ip <IP>
```

Der IP-Ban wird aufgehoben.

> [!TIP]
> In der Serverkonsole gibst Du die Befehle ohne `/` ein, z.B. `kick Spielername`.

### Alle Befehle

| Befehl | Beschreibung |
|--------|-------------|
| `/kick <Name> [Grund]` | Spieler kicken |
| `/ban <Name> [Grund]` | Spieler bannen |
| `/ban-ip <IP>` | IP-Adresse bannen |
| `/pardon <Name>` | Spieler entbannen |
| `/pardon-ip <IP>` | IP-Ban aufheben |
