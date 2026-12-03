---
slug: "map-aendern"
language: "de"
title: "So änderst Du die Map auf Deinem 7 Days to Die Server"
description: "Map auf einem 7 Days to Die Server ändern"
tags: []
date: "2026-03-18"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["7-days-to-die"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Map ändern"
sort: 5
related: ["gameserver/7-days-to-die/add-mods", "gameserver/7-days-to-die/add-savegame", "gameserver/7-days-to-die/create-backup", "gameserver/7-days-to-die/download-savegame"]
---

Du kannst zwischen der handgestalteten Map **Navezgane**, vorgenerierten Maps (**Pregen**) und einer zufällig generierten Welt (**RWG**) wählen.

## Map ändern

1. **Config-Editor öffnen**\
   Öffne die Verwaltung Deines Servers und klicke in der linken Seitenleiste auf **Config-Editor**.

2. **Map festlegen**\
   Klicke links unter **Einstellungen** auf die Kategorie **Welt** und trage im Feld **Welt** den gewünschten Wert ein. Der Standardwert ist `Navezgane`.

   | Wert | Beschreibung |
   |------|-------------|
   | `Navezgane` | Die handgestaltete Standard-Map |
   | `RWG` | Zufällig generierte Welt |
   | `Pregen06k01` bis `Pregen06k04` | Vorgenerierte 6k-Maps |
   | `Pregen08k01` bis `Pregen08k04` | Vorgenerierte 8k-Maps |
   | `Pregen10k01` bis `Pregen10k04` | Vorgenerierte 10k-Maps |

3. **Prüfen und speichern**\
   Klicke auf **Prüfen und speichern**. Läuft Dein Server, wähle im Dialog **Änderungen speichern** unter **Beim Speichern** die Option **Neu starten** und bestätige mit **Stoppen, speichern und starten**.

Das Feld **Welt** schreibt den Eintrag `GameWorld` in die Datei `serverconfig.xml` im Hauptverzeichnis Deines Servers. Du kannst ihn bei gestopptem Server auch per [SFTP](/tutorials/gameserver/establish-sftp-connection) direkt in der Datei ändern:

```xml
<property name="GameWorld" value="Navezgane"/>
```

## Zufällige Welt konfigurieren (RWG)

Wenn Du `RWG` als Map gewählt hast, kannst Du die Weltgenerierung in derselben Kategorie **Welt** zusätzlich anpassen:

| Einstellung im Config-Editor | Eintrag in der serverconfig.xml | Beschreibung |
|------------------------------|---------------------------------|-------------|
| **Seed der Zufallswelt** | `WorldGenSeed` | Der Seed für die Weltgenerierung (beliebiger Text, Standard: `MyGame`) |
| **Größe der Zufallswelt** | `WorldGenSize` | Kartengröße: `6144`, `8192` oder `10240` Blöcke (Standard: `6144`) |

```xml
<property name="GameWorld" value="RWG"/>
<property name="WorldGenSeed" value="MeinSeed"/>
<property name="WorldGenSize" value="6144"/>
```

> [!NOTE]
> Je größer die Welt, desto mehr Ressourcen benötigt der Server. Eine Größe von `6144` ist für die meisten Server empfehlenswert.

> [!WARNING]
> Beim Wechseln der Map wird die bestehende Welt nicht gelöscht. Wenn Du zu einer neuen zufälligen Welt wechseln möchtest, ändere den **Seed der Zufallswelt** oder lösche den bestehenden Weltordner unter `/.local/share/7DaysToDie/Saves/`.
