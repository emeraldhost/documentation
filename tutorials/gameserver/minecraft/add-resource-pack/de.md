---
slug: "ressourcenpaket-hinzufuegen"
language: "de"
title: "So fügst Du ein Ressourcenpaket auf Deinem Minecraft Java Edition Server hinzu"
description: "Ein Ressourcenpaket per Download-Link im Config-Editor Deines Minecraft Java Edition Servers einbinden, austauschen oder entfernen"
tags: []
date: "2026-12-28"
visibility: "public"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Ressourcenpaket hinzufügen"
sort: 34
related: ["gameserver/use-config-editor", "gameserver/minecraft/change-server-icon", "gameserver/minecraft/change-motd", "gameserver/minecraft/install-plugins"]
---

Ein **Ressourcenpaket** (Resource Pack, früher Texturenpaket) ändert das Aussehen und die Sounds von Minecraft. Bei der Java Edition lädst Du es nicht auf den Server hoch: Du trägst im **Config-Editor** einen Download-Link ein, und Minecraft bietet Deinen Spielern das Paket beim Beitreten an.

> [!NOTE]
> Diese Anleitung gilt für die Java Edition. Für einen Bedrock-Server lies [Behavior und Resource Packs hinzufügen](/tutorials/gameserver/minecraft-bedrock/add-behavior-und-resource-packs).

## Ressourcenpaket vorbereiten

1. **Paket prüfen**\
   Das Ressourcenpaket muss eine ZIP-Datei sein und zu Deiner Minecraft-Version passen. Die Datei `pack.mcmeta` liegt direkt in der ZIP-Datei, nicht in einem Unterordner:

   ```text
   pack.zip
   ├── pack.mcmeta
   ├── pack.png
   └── assets/
   ```

   Das Paket darf höchstens 250 MB groß sein, bei älteren Minecraft-Versionen weniger.

2. **Paket hochladen**\
   Lade die ZIP-Datei an einen Ort im Internet hoch, der direkte Download-Links bietet, z.B. auf Deinen eigenen Webspace.

3. **Link testen**\
   Öffne den Link in einem privaten Browserfenster. Der Download muss sofort starten, ohne Anmeldung und ohne eine Seite mit Download-Button.

## Ressourcenpaket im Config-Editor eintragen

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Expertenmodus einschalten**\
   Wechsle oben auf **Expertenmodus**. Im **Einfachen Modus** siehst Du die Einstellungen für Ressourcenpakete nicht.

3. **Einstellung finden**\
   Gib in das Feld **Name oder Schlüssel suchen** `resource-pack` ein. Die Einstellungen **Ressourcenpaket (URL)** und **Ressourcenpaket erzwingen** stehen in der Kategorie **Allgemein**.

4. **Link eintragen**\
   Trage den Download-Link unter **Ressourcenpaket (URL)** ein, z.B. `https://emerald.game/pack.zip`.

5. **Paket erzwingen (optional)**\
   Schalte **Ressourcenpaket erzwingen** ein, wenn alle Spieler das Paket nutzen sollen. Wer es ablehnt, kann dem Server dann nicht beitreten. Diese Einstellung gibt es ab Minecraft 1.17.

   ![Config-Editor im Expertenmodus mit der Suche nach „resource-pack“: das Feld „Ressourcenpaket (URL)“ mit dem Link https://emerald.game/pack.zip (1) und der eingeschaltete Schalter „Ressourcenpaket erzwingen“ (2)](images/01-ressourcenpaket.webp)

6. **Prüfen und speichern**\
   Klicke unten in der Leiste **Ungespeicherte Änderungen** auf **Prüfen und speichern**. Ist Dein Server gestoppt, wird die Änderung direkt gespeichert und gilt beim nächsten Start.

7. **Server neu starten**\
   Läuft Dein Server, öffnet sich der Dialog **Änderungen speichern**. Lass unter **Beim Speichern** die Voreinstellung **Neu starten** ausgewählt und klicke auf **Stoppen, speichern und starten**.

   ![Dialog „Änderungen speichern“, unter „Beim Speichern“ ist „Neu starten“ gewählt und „Ohne Neustart“ gesperrt (1), der Button „Stoppen, speichern und starten“ (2)](images/02-aenderungen-speichern.webp)

> [!WARNING]
> Beim Speichern mit Neustart werden alle Spieler vom Server getrennt.

> [!NOTE]
> Bist Du nicht Inhaber des Teams, brauchst Du in Deiner Rolle das Recht **Config-Editor**, sonst siehst Du den Eintrag in der Seitenleiste nicht.

## Ressourcenpaket austauschen oder entfernen

- **Austauschen:** Lade die neue Version unter einem neuen Dateinamen hoch, z.B. `pack-2.zip`, und trage den neuen Link ein. Bleibt der Link gleich, kann Minecraft bei Deinen Spielern weiter die alte Version verwenden.
- **Prüfsumme:** Steht in Deiner `server.properties` bei `resource-pack-sha1` ein Wert, passt er nicht mehr zur neuen Datei. Leere ihn im Config-Editor oder trage die SHA-1-Prüfsumme der neuen Datei ein.
- **Entfernen:** Leere das Feld **Ressourcenpaket (URL)** und schalte **Ressourcenpaket erzwingen** aus.

Speichere die Änderung danach wie oben über **Prüfen und speichern**.

## Das Ressourcenpaket wird nicht geladen

| Problem | Lösung |
| ------- | ------ |
| Beim Beitreten erscheint keine Abfrage | Prüfe, ob der Link gespeichert ist und der Server danach neu gestartet wurde. Bearbeite außerdem in Minecraft den Eintrag in der Serverliste: **Server-Ressourcenpakete** darf dort nicht deaktiviert sein. |
| Der Download schlägt fehl | Öffne den Link in einem privaten Browserfenster. Startet der Download nicht sofort, ist es kein direkter Download-Link. |
| Das Paket wird geladen, aber nichts ändert sich | Prüfe, ob `pack.mcmeta` direkt in der ZIP-Datei liegt und das Paket zu Deiner Minecraft-Version passt. |

> [!TIP]
> Möchtest Du ein Ressourcenpaket nur für Dich nutzen, brauchst Du dafür keine Einstellung am Server. Füge es in Minecraft unter **Optionen** > **Ressourcenpakete** hinzu.
