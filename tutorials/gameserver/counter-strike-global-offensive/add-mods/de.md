---
slug: "mods-hinzufuegen"
language: "de"
title: "So fügst Du Mods zu Deinem Counter-Strike Global Offensive Server hinzu"
description: "Mods und Plugins auf einem Counter-Strike Global Offensive Server hinzufügen"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["counter-strike-global-offensive"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Mods hinzufügen"
sort: 3
related: ["gameserver/counter-strike-global-offensive/add-admin", "gameserver/counter-strike-global-offensive/create-backup", "gameserver/counter-strike-global-offensive/join-server", "gameserver/counter-strike-global-offensive/kick-ban-players"]
---

Plugins laufen auf einem Counter-Strike Global Offensive Server über **Metamod:Source** und **SourceMod**. Du benötigst **beides**: Metamod:Source klinkt sich in die Source Engine ein, SourceMod stellt darauf aufbauend die Plugin-Umgebung und die Adminfunktionen bereit.

> [!IMPORTANT]
> Dein Server läuft unter Linux. Lade deshalb bei Metamod:Source und SourceMod immer das **Linux-Paket** (`.tar.gz`) herunter – das `.zip`-Paket ist die Windows-Variante und funktioniert nicht.

> [!IMPORTANT]
> Verwende bei beiden die Reihe **1.12**. Metamod:Source in der Version **2.0** ist für Source 2 und damit ausschließlich für Counter-Strike 2 gedacht – auf einem Counter-Strike Global Offensive Server funktioniert sie nicht.

> [!NOTE]
> **Bereits vorinstalliert**\
> Metamod:Source und SourceMod der Reihe 1.12 sind bei der Installation Deines Servers bereits dabei, eine Neuinstallation spielt sie erneut auf. Die beiden folgenden Abschnitte brauchst Du nur, wenn Du eine neuere Version einspielen oder eine entfernte Installation wiederherstellen möchtest. Für Plugins kannst Du direkt bei [Plugins installieren](#plugins-installieren) weitermachen.

> [!NOTE]
> Deine Mitspieler müssen nichts installieren. Plugins werden ausschließlich serverseitig ausgeführt, es sind keine Downloads auf Spielerseite nötig.

## Metamod:Source installieren

1. **Metamod:Source herunterladen**\
   Lade die aktuelle stabile Version von [Metamod:Source](https://www.metamodsource.net/downloads.php?branch=stable) (Reihe 1.12) als **Linux**-Paket (`.tar.gz`) herunter.

2. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

3. **Per SFTP verbinden**\
   Verbinde Dich per [SFTP](/tutorials/gameserver/establish-sftp-connection) mit Deinem Server.

4. **Dateien hochladen**\
   Entpacke das Archiv und lade den enthaltenen `addons`-Ordner in folgendes Verzeichnis hoch:

   ```text
   /csgo/
   ```

   Danach existiert der Ordner `/csgo/addons/metamod/`.

5. **Server starten**\
   Starte Deinen Server und prüfe in der Serverkonsole mit `meta version`, ob Metamod:Source geladen wurde.

> [!NOTE]
> Eine eigene `metamod.vdf` musst Du nicht anlegen – seit Metamod:Source 1.10.0 liegt die passende Datei dem Paket bereits bei. Auch ein Eintrag in einer `gameinfo.gi` ist nicht nötig, das betrifft ausschließlich Counter-Strike 2.

## SourceMod installieren

1. **SourceMod herunterladen**\
   Lade die aktuelle stabile Version von [SourceMod](https://www.sourcemod.net/downloads.php) (Reihe 1.12) als **Linux**-Paket (`.tar.gz`) herunter.

2. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

3. **Dateien hochladen**\
   Entpacke das Archiv und lade die enthaltenen Ordner `addons` und `cfg` per [SFTP](/tutorials/gameserver/establish-sftp-connection) in folgendes Verzeichnis hoch:

   ```text
   /csgo/
   ```

   Vorhandene Ordner werden dabei ergänzt, nicht ersetzt. Danach existiert der Ordner `/csgo/addons/sourcemod/`.

4. **Server starten**\
   Starte Deinen Server und prüfe in der Serverkonsole mit `sm version`, ob SourceMod geladen wurde.

## Plugins installieren

1. **Plugin herunterladen**\
   Lade das gewünschte Plugin herunter. Fertige Plugins liegen als `.smx`-Datei vor.

2. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

3. **Plugin hochladen**\
   Lade die `.smx`-Datei per [SFTP](/tutorials/gameserver/establish-sftp-connection) in folgendes Verzeichnis hoch:

   ```text
   /csgo/addons/sourcemod/plugins/
   ```

4. **Server starten**\
   Starte Deinen Server und prüfe mit `sm plugins list`, ob das Plugin geladen wurde.

> [!WARNING]
> Nicht jedes SourceMod-Plugin unterstützt Counter-Strike Global Offensive. Prüfe vor dem Hochladen, ob das Plugin ausdrücklich für CS:GO angeboten wird.

## Eigene Maps hinzufügen

> [!TIP]
> Ohne SFTP geht es in der Verwaltung unter **Welten**: Dort lädst Du eine Map als `.bsp`- oder `.zip`-Datei hoch und aktivierst sie. Dein Server startet dann mit dieser Map, das entspricht dem Feld **Startkarte** im **Config-Editor**.

1. **Map herunterladen**\
   Lade die gewünschte Map herunter. Maps liegen als `.bsp`-Datei vor, teilweise zusammen mit weiteren Dateien wie Sounds oder Modellen.

2. **Server stoppen**\
   Stoppe Deinen Server über die Verwaltung.

3. **Map hochladen**\
   Lade die `.bsp`-Datei per [SFTP](/tutorials/gameserver/establish-sftp-connection) in folgendes Verzeichnis hoch:

   ```text
   /csgo/maps/
   ```

4. **Server starten**\
   Starte Deinen Server. Mit `changelevel <Mapname>` in der Serverkonsole wechselst Du auf die neue Map.

> [!WARNING]
> Eigene Maps liegen nur auf dem Server. Deine Mitspieler benötigen die Map ebenfalls. Ist im **Config-Editor** im **Expertenmodus** der Schalter **Downloads vom Server** an (Standard), laden sie die Map beim Verbinden direkt vom Server, das dauert aber. Schneller geht es mit FastDL.

## FastDL einrichten

Über FastDL laden Deine Mitspieler eigene Maps und Zusatzdateien beim Verbinden automatisch von einem Webspace herunter, statt sie manuell installieren zu müssen.

1. **Dateien auf den Webspace legen**\
   Lege auf Deinem Webspace einen Ordner an und bilde darin die Ordnerstruktur des Servers nach, zum Beispiel `maps/`, `sound/` und `models/`. Kopiere die benötigten Dateien in die passenden Ordner.

2. **Dateien komprimieren**\
   Komprimiere die Dateien auf dem Webspace im `.bz2`-Format. Aus `de_beispiel.bsp` wird so `de_beispiel.bsp.bz2`.

3. **Download-Adresse eintragen**\
   Öffne in der Verwaltung den **Config-Editor**, schalte den **Expertenmodus** ein und trage im Bereich **Sicherheit** im Feld **FastDL-URL** die Adresse Deines FastDL-Ordners ein, zum Beispiel:

   ```text
   https://emerald.game/fastdl/
   ```

   Der Config-Editor schreibt sie als `sv_downloadurl` in die `/csgo/cfg/server.cfg`.

4. **Server starten**\
   Klicke auf **Prüfen und speichern** und wähle **Neu starten**.

> [!NOTE]
> Die Dateien müssen auf dem Server **und** auf dem Webspace liegen. Der Server lädt die Map selbst aus `/csgo/maps/`, Deine Mitspieler holen sie sich über die FastDL-Adresse.

## Ordnerstruktur im Überblick

```text
/csgo/addons/metamod/
/csgo/addons/sourcemod/
/csgo/addons/sourcemod/plugins/     <- .smx-Plugindateien
/csgo/addons/sourcemod/configs/     <- Konfigurationen, z.B. Adminlisten
/csgo/maps/                         <- Maps
/csgo/cfg/                          <- server.cfg und weitere Konfigurationen
```

## Installation prüfen

Gib die folgenden Befehle in der Serverkonsole ein:

| Befehl | Beschreibung |
|--------|-------------|
| `meta version` | Version von Metamod:Source anzeigen |
| `meta list` | Von Metamod geladene Erweiterungen anzeigen |
| `sm version` | Version von SourceMod anzeigen |
| `sm plugins list` | Geladene SourceMod-Plugins anzeigen |

> [!WARNING]
> Antwortet der Server auf einen dieser Befehle mit `Unknown command`, wurde die jeweilige Komponente nicht geladen. Prüfe in dem Fall, ob Du das Linux-Paket der Reihe 1.12 verwendet hast und ob die Ordner tatsächlich unter `/csgo/addons/` liegen.

> [!WARNING]
> Stoppe Deinen Server immer, bevor Du Dateien hochlädst.

> [!TIP]
> Wie Du Dir mit SourceMod anschließend Adminrechte gibst, erfährst Du unter [Admin hinzufügen](/tutorials/gameserver/counter-strike-global-offensive/add-admin).
