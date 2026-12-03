---
slug: "server-passwort-aendern"
language: "de"
title: "So änderst Du das Server Passwort Deines Enshrouded Servers"
description: "Server Passwort auf einem Enshrouded Server ändern"
tags: []
date: "2026-05-29"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Server Passwort ändern"
sort: 9
related: ["gameserver/enshrouded/add-savegame", "gameserver/enshrouded/adjust-difficulty", "gameserver/enshrouded/control-automatic-updates", "gameserver/enshrouded/create-backup"]
---

In Enshrouded gibt es kein einzelnes Server-Passwort. Die Passwörter hängen an **Rollen**: Jede Rolle hat ein eigenes Passwort und eigene Rechte. Spieler erhalten je nach eingegebenem Passwort die Rechte der entsprechenden Rolle. Die Passwörter änderst Du in der Verwaltung im **Config-Editor**.

## Passwort ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und navigiere zum **Config-Editor**.

2. **Rollen öffnen**\
   Wähle die Kategorie **Rollen und Passwörter**. Unter **Rollen** siehst Du alle Rollen Deines Servers.

3. **Passwort anpassen**\
   Trage im Feld **Passwort** der gewünschten Rolle Dein neues Passwort ein. Das Passwort darf höchstens 64 Zeichen lang sein, und jede Rolle braucht ein anderes Passwort.

4. **Speichern**\
   Speichere Deine Änderungen. Enshrouded schreibt die `enshrouded_server.json` beim Beenden selbst neu, deshalb stoppt der Config-Editor einen laufenden Server zum Speichern.

> [!IMPORTANT]
> Nach der Installation stehen in den Rollen Platzhalter wie `AdminXXXXXXXX` oder `FriendXXXXXXXX`. Ersetze sie durch eigene Passwörter, bevor Du Deinen Server weitergibst.

## Rollen nach der Installation

| Rolle | Rechte |
|--------|--------|
| `Admin` | Volle Rechte: kicken/bannen, Truhen öffnen, Welt und Basis bearbeiten, Basis erweitern |
| `Friend` | Truhen öffnen, Welt und Basis bearbeiten – aber keine Basis erweitern, kein Kick/Ban |
| `Guest` | Nur die Welt bearbeiten |
| `Visitor` | Keine Bearbeitungsrechte – nur beitreten und umsehen |

Wie Du die Rechte einer Rolle änderst oder eigene Rollen anlegst, liest Du unter [Admin hinzufügen](/tutorials/gameserver/enshrouded/add-admin).

## Passwort per SFTP ändern

Die Rollen stehen im Abschnitt `userGroups` der Datei `enshrouded_server.json` im Hauptverzeichnis. Jede Rolle hat dort ein Feld `password`:

```json
"userGroups": [
    {
        "name": "Admin",
        "password": "DEIN_ADMIN_PASSWORT",
        "canKickBan": true,
        "canAccessInventories": true,
        "canEditWorld": true,
        "canEditBase": true,
        "canExtendBase": true,
        "reservedSlots": 0
    }
]
```

> [!WARNING]
> Stoppe Deinen Server, bevor Du die Datei per [SFTP](/tutorials/gameserver/establish-sftp-connection) bearbeitest. Ein laufender Server überschreibt Deine Änderungen beim Beenden.

> [!TIP]
> Prüfe die Datei nach dem Bearbeiten mit einem JSON-Formatter wie [JSONLint](https://jsonlint.com/) – ein fehlendes oder überzähliges Komma reicht, damit der Server Deine neuen Passwörter verwirft.

> [!TIP]
> Um eine Rolle ohne Passwort zugänglich zu machen, lässt Du das Feld **Passwort** leer. Spieler können dieser Rolle dann ohne Passwort beitreten. Mach das nie bei einer Rolle mit Adminrechten.
