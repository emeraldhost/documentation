---
slug: "admin-hinzufuegen"
language: "de"
title: "So fügst Du einen Admin auf Deinem Enshrouded Server hinzu"
description: "Admin auf einem Enshrouded Server hinzufügen"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Admin hinzufügen"
sort: 1
related: ["gameserver/enshrouded/add-savegame", "gameserver/enshrouded/adjust-difficulty", "gameserver/enshrouded/change-server-password", "gameserver/enshrouded/control-automatic-updates"]
---

Enshrouded kennt keinen Admin, den Du per Name oder ID einträgst. Adminrechte hängen an **Rollen**: Jede Rolle hat eigene Rechte und ein eigenes Passwort. Wer beim Beitritt das Passwort der Admin-Rolle eingibt, spielt mit deren Rechten. Die Rollen stellst Du in der Verwaltung im **Config-Editor** ein, sie stehen im Abschnitt `userGroups` der Datei `enshrouded_server.json`.

> [!NOTE]
> Ein eigenes Server-Passwort oder Admin-Passwort gibt es bei Enshrouded nicht. Die Passwörter der Rollen sind gleichzeitig die Passwörter zum Beitreten.

## Adminrechte vergeben

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und navigiere zum **Config-Editor**.

2. **Rollen öffnen**\
   Wähle die Kategorie **Rollen und Passwörter**. Unter **Rollen** findest Du nach der Installation die Rollen `Admin`, `Friend`, `Guest` und `Visitor`.

3. **Rechte der Admin-Rolle prüfen**\
   In der Rolle `Admin` sollten alle Schalter eingeschaltet sein: **Kicken und bannen**, **Truhen öffnen**, **Welt bearbeiten**, **Basis bearbeiten** und **Basis erweitern**.

4. **Passwort vergeben**\
   Im Feld **Passwort** steht nach der Installation ein Platzhalter wie `AdminXXXXXXXX`. Ersetze ihn unbedingt durch ein Passwort, das nur Deine Admins kennen. Jede Rolle braucht ein anderes Passwort. Mehr dazu unter [Server Passwort ändern](/tutorials/gameserver/enshrouded/change-server-password).

5. **Speichern**\
   Speichere Deine Änderungen. Enshrouded schreibt die `enshrouded_server.json` beim Beenden selbst neu, deshalb stoppt der Config-Editor einen laufenden Server zum Speichern. Wie das Speichern abläuft, erfährst Du unter [Config-Editor nutzen](/tutorials/gameserver/use-config-editor).

> [!IMPORTANT]
> Lass das Feld **Passwort** der Admin-Rolle niemals leer. Eine Rolle ohne Passwort steht jedem offen – jeder Spieler, der Deinen Server findet, bekäme damit volle Adminrechte.

## Als Admin beitreten

1. **Server beitreten**\
   Verbinde Dich wie unter [Server beitreten](/tutorials/gameserver/enshrouded/join-server) beschrieben mit Deinem Server.

2. **Admin-Passwort eingeben**\
   Gib im Passwort-Fenster das Passwort der Rolle `Admin` ein. Das eingegebene Passwort entscheidet, in welche Rolle Du eingeordnet wirst und welche Rechte Du bekommst.

> [!TIP]
> Setzt Du bei einer Rolle **Reservierte Plätze** auf `1` oder höher, bleiben so viele Plätze für diese Rolle frei. Der Server wird für Spieler anderer Rollen als voll angezeigt, sobald sie einen dieser Plätze belegen würden. So kommst Du als Admin auch dann noch auf Deinen Server, wenn er gut besucht ist.

## Rechte einer Rolle

| Feld im Config-Editor | Schlüssel in der Datei | Bedeutung |
|-----------|-------|-----------|
| **Name** | `name` | Name der Rolle |
| **Passwort** | `password` | Passwort, mit dem Spieler in dieser Rolle beitreten |
| **Kicken und bannen** | `canKickBan` | Spieler kicken und bannen |
| **Truhen öffnen** | `canAccessInventories` | Truhen und Lager in Basen öffnen und Dinge herausnehmen |
| **Welt bearbeiten** | `canEditWorld` | Terraforming und andere Eingriffe in die Welt außerhalb der Basen |
| **Basis bearbeiten** | `canEditBase` | In Basen bauen, abreißen und Dinge umstellen |
| **Basis erweitern** | `canExtendBase` | Flammenaltäre setzen und Basen vergrößern |
| **Reservierte Plätze** | `reservedSlots` | Plätze, die für diese Rolle freigehalten werden (`0` bis `16`) |

Diese Rechte steuern nur Basen, Behälter, die Welt außerhalb der Basen und die Moderation. Kämpfen, Looten, Erkunden und der Fortschritt in der Spielwelt sind in den Rollen `Admin` und `Friend` ausdrücklich erlaubt.

## Eigene Rolle anlegen

Du kannst zusätzlich eigene Rollen anlegen, zum Beispiel eine Moderator-Rolle, die zwar kicken darf, aber keine Flammenaltäre setzen kann. Füge dazu unter **Rollen** einen weiteren Eintrag hinzu, gib ihm unter **Name** z.B. `Moderator`, ein eigenes **Passwort** und schalte die gewünschten Rechte ein. Insgesamt sind bis zu 16 Rollen möglich.

> [!TIP]
> Vergib für jede Rolle ein eigenes Passwort. Nur so ist eindeutig, welche Rechte ein Spieler mit seinem Passwort bekommt.

> [!IMPORTANT]
> Das Feld `password` ganz oben in der Datei stammt aus der Zeit vor den Rollen und ist nach der Installation nicht vorhanden. Steht dort ein Passwort, legt das Spiel daraus eine Rolle namens `default` an, die die Rechte der Rolle `Friend` bekommt – also keine Adminrechte und kein Kick/Ban. Füge dieses Feld nicht hinzu und vergib Adminrechte ausschließlich über die Rollen.

> [!NOTE]
> Beim Serverstart schreibt die Verwaltung nur die Werte `name`, `slotCount`, `queryPort` und `gameSettingsPreset` neu. Deine Rollen bleiben dabei erhalten. Bearbeitest Du die `enshrouded_server.json` lieber per [SFTP](/tutorials/gameserver/establish-sftp-connection), stoppe Deinen Server vorher, sonst überschreibt er Deine Änderungen beim Beenden.

Was ein Admin mit dem Recht **Kicken und bannen** im Spiel tun kann, liest Du unter [Spieler kicken und bannen](/tutorials/gameserver/enshrouded/kick-ban-players).
