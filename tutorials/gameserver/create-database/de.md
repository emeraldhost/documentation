---
slug: "datenbank-erstellen"
language: "de"
title: "So erstellst Du eine Datenbank und greifst auf phpMyAdmin zu"
description: "MySQL-Datenbank für Deinen Gameserver erstellen und mit phpMyAdmin verwalten"
tags: []
date: "2026-04-14"
visibility: "public"
updated: "2026-12-28"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "Das EmeraldHost-Team teilt sein Wissen, damit Du das Beste aus Deinem Server herausholst."
available_languages: ["de", "en"]
short_title: "Datenbank erstellen"
sort: 8
related: ["gameserver/establish-sftp-connection", "gameserver/create-backup", "gameserver/change-resources", "general/teams/manage-roles-and-permissions"]
---

Du kannst für Deinen Gameserver eigene MySQL-Datenbanken anlegen, zum Beispiel für Plugins, Mods oder Web-Oberflächen. Die Zugangsdaten wie Host, Port und Benutzer kopierst Du direkt aus der Verwaltung, und über phpMyAdmin verwaltest Du Deine Datenbank bequem im Browser.

Lieber als Video? [Hier zeigen wir es Dir ab Minute 3:17](https://www.youtube.com/watch?v=3WMzKlHt1gg&t=197s):

<!-- markdownlint-disable-next-line MD034 -->
https://www.youtube.com/watch?v=3WMzKlHt1gg

> [!NOTE]
> Für Datenbanken brauchst Du in Deinem Team das Recht **Datenbanken**. Damit kannst Du Datenbanken erstellen, verwalten und löschen. Mehr dazu unter [Rollen und Rechte verwalten](/tutorials/general/teams/manage-roles-and-permissions).

## Datenbank erstellen

1. **Verwaltung öffnen**\
   Öffne die Verwaltung Deines Servers.

2. **Datenbanken öffnen**\
   Klicke in der linken Seitenleiste auf **Datenbanken**.

3. **Neue Datenbank anlegen**\
   Klicke auf **Datenbank erstellen**. Es öffnet sich der Dialog **Datenbank erstellen**.

4. **Datenbankname eintragen**\
   Trage im Pflichtfeld **Datenbankname** einen Namen für Deine Datenbank ein, z.B. `plugins`. Der Name darf höchstens 48 Zeichen lang sein.

   ![Dialog „Datenbank erstellen“ mit dem Namen „plugins“ im Feld „Datenbankname“ (1) und markiertem Button „Datenbank erstellen“ (2)](images/01-datenbank-erstellen.webp)

5. **Erstellen**\
   Klicke auf **Datenbank erstellen**. Nach der Meldung „Datenbank erstellt“ erscheint die neue Datenbank in der Tabelle.

Neue Datenbanken nehmen Verbindungen von jeder Adresse an. Einschränken musst Du dabei nichts.

> [!NOTE]
> Wie viele Datenbanken Du noch anlegen kannst, zeigt Dir das Badge oben auf der Seite, z.B. „noch 3 von 3 Datenbanken möglich“. Sind alle Plätze belegt, kannst Du keine weitere Datenbank anlegen. Wie Du mehr Plätze hinzubuchst, liest Du weiter unten unter „Datenbank-Plätze erweitern“.

## Zugangsdaten verwenden

In der Tabelle auf der Seite **Datenbanken** siehst Du zu jeder Datenbank diese Spalten:

| Spalte | Bedeutung |
| --- | --- |
| **Datenbankname** | Name der Datenbank, darunter ihre ID |
| **Benutzername** | Benutzer für die Anmeldung an der Datenbank |
| **Passwort** | Passwort des Datenbank-Benutzers, verdeckt. Über das Augen-Symbol blendest Du es ein. |
| **Datenbank-Host** | Adresse des Datenbankservers inklusive Port, z.B. `db1.cgn1.emeraldhost.de:3306` |
| **phpMyAdmin** | Button **phpMyAdmin**, öffnet phpMyAdmin in einem neuen Tab |

Mit einem Klick auf **Benutzername** oder **Datenbank-Host** kopierst Du den Wert in die Zwischenablage.

![Tabelle der Seite „Datenbanken“ mit der Datenbank s7_plugins: markiert sind der Benutzername (1) und das Augen-Symbol in der Spalte „Passwort“ (2)](images/02-zugangsdaten-tabelle.webp)

Die Zugangsdaten trägst Du in die Konfiguration Deines Plugins oder Deiner Mod ein. Übernimm den Datenbanknamen genau so, wie er in der Tabelle steht. Der **Datenbank-Host** enthält Host und Port, getrennt durch einen Doppelpunkt. Verlangt Deine Konfiguration beides in getrennten Feldern, trägst Du z.B. `db1.cgn1.emeraldhost.de` als Host und `3306` als Port ein.

> [!NOTE]
> Viele Java-basierte Anwendungen, zum Beispiel Minecraft-Plugins, erwarten die Verbindungsdaten als JDBC-URL. Diese setzt sich aus Host, Port und Datenbankname zusammen, z.B. `jdbc:mysql://db1.cgn1.emeraldhost.de:3306/<Datenbankname>`. Benutzername und Passwort trägst Du in der Regel in eigene Felder ein.

Bei älteren Datenbanken, die nur Verbindungen von bestimmten Adressen erlauben, steht unter dem Namen zusätzlich **Fernzugriff** mit den erlaubten Adressen.

## Datenbank verwalten

Über das Menü (**…**) am Ende einer Tabellenzeile stehen Dir diese Aktionen zur Verfügung:

| Aktion | Beschreibung |
| --- | --- |
| **Verbindung kopieren** | Kopiert die Verbindungsdaten in der Form `mysql://<Benutzername>@<Host>:<Port>/<Datenbankname>`. Das Passwort ist darin nicht enthalten. |
| **Passwort ändern** | Erzeugt ein neues Passwort für die Datenbank. |
| **Löschen** | Entfernt die Datenbank samt Inhalt. |

### Passwort ändern

1. **Menü öffnen**\
   Klicke in der Zeile Deiner Datenbank auf das Menü (**…**) und wähle **Passwort ändern**.

   ![Geöffnetes Menü (…) der Datenbank s7_plugins mit markiertem Eintrag „Passwort ändern“](images/03-menue-passwort-aendern.webp)

2. **Bestätigen**\
   Im Dialog **Passwort ändern** steht der Hinweis „Dies generiert ein neues Passwort. Das alte Passwort funktioniert nicht mehr.“ Klicke auf **Passwort ändern**, um das neue Passwort zu erzeugen, oder auf **Abbrechen**, um nichts zu ändern.

3. **Neues Passwort übernehmen**\
   Blende das neue Passwort in der Spalte **Passwort** über das Augen-Symbol ein und trage es überall ein, wo die Datenbank verwendet wird.

> [!WARNING]
> Nach dem Ändern funktioniert das alte Passwort nicht mehr. Aktualisiere es deshalb in allen Plugins, Mods und Tools, die auf die Datenbank zugreifen, sonst können sie sich nicht mehr verbinden.

### Datenbank löschen

1. **Menü öffnen**\
   Klicke in der Zeile Deiner Datenbank auf das Menü (**…**) und wähle **Löschen**.

2. **Löschen bestätigen**\
   Im Dialog **Datenbank löschen** klickst Du auf **Datenbank löschen** oder auf **Abbrechen**, um nichts zu ändern.

> [!CAUTION]
> Alle Daten in dieser Datenbank werden dauerhaft gelöscht. Diese Aktion kann nicht rückgängig gemacht werden. Exportiere wichtige Daten vorher über phpMyAdmin.

## Datenbank-Plätze erweitern

Standardmäßig sind 3 Datenbanken inklusive. Reichen sie nicht aus, buchst Du weitere Plätze hinzu. Das darf nur der Inhaber des Teams.

1. **Erweitern starten**\
   Klicke auf der Seite **Datenbanken** auf **Datenbank-Plätze erweitern**. Es öffnet sich der Dialog **Ressourcen ändern**.

2. **Anzahl wählen**\
   Stelle im Schritt **Konfiguration** mit dem Regler **Datenbanken** die gewünschte Anzahl ein. Zur Auswahl stehen die Stufen 3, 4, 5, 10, 15 und 20. 3 sind inklusive, weitere Stufen sind kostenpflichtig. Unten im Dialog siehst Du die Preisänderung und unter **Monatlicher Preis** den neuen Monatspreis.

   ![Dialog „Ressourcen ändern“ im Schritt „Konfiguration“ mit dem Regler „Datenbanken“ auf 5 Datenbanken (1) und dem neuen Monatspreis unter „Monatlicher Preis“ (2)](images/04-datenbank-plaetze-regler.webp)

3. **Bezahlen**\
   Wählst Du eine kostenpflichtige Stufe, klicke auf **Weiter** und entscheide im Schritt **Bezahlung**, ob Du den Unterschied jetzt zahlst (**Unterschied jetzt zahlen**) oder mit Laufzeit bezahlst (**Mit Laufzeit bezahlen**, Dein Server läuft dann etwas kürzer). Bei der Option steht, bis wann Dein Server danach läuft.

4. **Prüfen und abschließen**\
   Prüfe im Schritt **Übersicht** Deine Auswahl und schließe die Änderung ab.

Mehr zum Dialog **Ressourcen ändern** findest Du unter [Ressourcen ändern](/tutorials/gameserver/change-resources).

## phpMyAdmin öffnen

1. **phpMyAdmin aufrufen**\
   Klicke in der Zeile Deiner Datenbank auf den Button **phpMyAdmin**. phpMyAdmin öffnet sich in einem neuen Tab.

2. **Anmelden und verwalten**\
   Melde Dich mit dem **Benutzernamen** und dem **Passwort** aus der Tabelle an. In phpMyAdmin kannst Du Tabellen ansehen und bearbeiten, SQL-Befehle ausführen sowie Daten importieren und exportieren.

> [!TIP]
> Möchtest Du den Inhalt Deiner Datenbank separat sichern, exportiere ihn über phpMyAdmin als SQL-Datei.
