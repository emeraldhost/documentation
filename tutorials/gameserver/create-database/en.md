---
slug: "create-database"
language: "en"
title: "How to Create a Database and Access phpMyAdmin"
description: "Create a MySQL database for your game server and manage it with phpMyAdmin"
tags: []
date: "2026-04-14"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Create Database"
sort: 8
related: ["gameserver/establish-sftp-connection", "gameserver/create-backup", "gameserver/change-resources", "general/teams/manage-roles-and-permissions"]
---

You can create your own MySQL databases for your game server, for example for plugins, mods or web interfaces. You copy credentials such as host, port and user directly from the dashboard, and phpMyAdmin lets you manage your database conveniently in the browser.

> [!NOTE]
> To use databases, you need the **Databases** permission in your team. It lets you create, manage and delete databases. Learn more in [Manage roles and permissions](/tutorials/general/teams/manage-roles-and-permissions).

## Create a database

1. **Open the dashboard**\
   Open the dashboard of your server.

2. **Open databases**\
   In the left sidebar, click **Databases**.

3. **Create a new database**\
   Click **Create Database**. The **Create Database** dialog opens.

4. **Enter the database name**\
   Enter a name for your database in the required **Database Name** field, e.g. `plugins`. The name can be at most 48 characters long.

   !["Create Database" dialog with the name "plugins" in the "Database Name" field (1) and the "Create Database" button highlighted (2)](images/01-datenbank-erstellen.en.webp)

5. **Create**\
   Click **Create Database**. After the message "Database created", the new database appears in the table.

New databases accept connections from any address. You don't need to restrict anything.

> [!NOTE]
> The badge at the top of the page shows how many databases you can still create, e.g. "3 of 3 databases left". If all slots are used, you cannot create another database. How to book more slots is explained further below under "Add database slots".

## Use the credentials

The table on the **Databases** page shows these columns for each database:

| Column | Meaning |
| --- | --- |
| **Database Name** | Name of the database, with its ID below it |
| **Username** | User for logging in to the database |
| **Password** | Password of the database user, hidden. Click the eye icon to reveal it. |
| **Database Host** | Address of the database server including the port, e.g. `db1.cgn1.emeraldhost.de:3306` |
| **phpMyAdmin** | **phpMyAdmin** button, opens phpMyAdmin in a new tab |

Click the **Username** or **Database Host** value to copy it to the clipboard.

![Table of the "Databases" page with the database s7_plugins: the username (1) and the eye icon in the "Password" column (2) are highlighted](images/02-zugangsdaten-tabelle.en.webp)

Enter the credentials in the configuration of your plugin or mod. Use the database name exactly as it appears in the table. The **Database Host** contains host and port, separated by a colon. If your configuration expects them in separate fields, enter e.g. `db1.cgn1.emeraldhost.de` as the host and `3306` as the port.

> [!NOTE]
> Many Java-based applications, for example Minecraft plugins, expect the connection details as a JDBC URL. It is made up of host, port and database name, e.g. `jdbc:mysql://db1.cgn1.emeraldhost.de:3306/<database name>`. Username and password usually go into separate fields.

For older databases that only allow connections from certain addresses, **Remote Access** with the allowed addresses is also shown below the name.

## Manage a database

The menu (**…**) at the end of a table row offers these actions:

| Action | Description |
| --- | --- |
| **Copy Connection** | Copies the connection details in the form `mysql://<username>@<host>:<port>/<database name>`. The password is not included. |
| **Rotate Password** | Generates a new password for the database. |
| **Delete** | Removes the database including its content. |

### Rotate the password

1. **Open the menu**\
   In the row of your database, click the menu (**…**) and select **Rotate Password**.

   ![Open menu (…) of the database s7_plugins with the "Rotate Password" entry highlighted](images/03-menue-passwort-aendern.en.webp)

2. **Confirm**\
   The **Rotate Password** dialog shows the hint "This will generate a new password. The old password will no longer work." Click **Rotate Password** to generate the new password, or **Cancel** to leave everything unchanged.

3. **Use the new password**\
   Reveal the new password in the **Password** column via the eye icon and enter it everywhere the database is used.

> [!WARNING]
> After the change, the old password no longer works. Update it in every plugin, mod and tool that accesses the database, otherwise they can no longer connect.

### Delete a database

1. **Open the menu**\
   In the row of your database, click the menu (**…**) and select **Delete**.

2. **Confirm deletion**\
   In the **Delete Database** dialog, click **Delete Database**, or **Cancel** to leave everything unchanged.

> [!CAUTION]
> All data in this database will be permanently deleted. This action cannot be undone. Export important data via phpMyAdmin first.

## Add database slots

3 databases are included by default. If they are not enough, you can book additional slots. Only the owner of the team can do this.

1. **Start the expansion**\
   On the **Databases** page, click **Add database slots**. The **Change resources** dialog opens.

2. **Choose the number**\
   In the **Configuration** step, use the **Databases** slider to set the number you want. The available steps are 3, 4, 5, 10, 15 and 20. 3 are included, further steps cost extra. At the bottom of the dialog you see the price change and the new **Monthly Price**.

   !["Change resources" dialog at the "Configuration" step with the "Databases" slider set to 5 databases (1) and the new monthly price under "Monthly Price" (2)](images/04-datenbank-plaetze-regler.en.webp)

3. **Pay**\
   If you choose a paid step, click **Next** and decide in the **Payment** step whether you pay the difference now (**Pay the difference now**) or pay with runtime (**Pay with runtime**, your server then runs a little shorter). Each option shows until when your server runs afterwards.

4. **Review and finish**\
   Check your selection in the **Review** step and complete the change.

You can find more about the **Change resources** dialog in [Change Resources](/tutorials/gameserver/change-resources).

## Open phpMyAdmin

1. **Open phpMyAdmin**\
   In the row of your database, click the **phpMyAdmin** button. phpMyAdmin opens in a new tab.

2. **Log in and manage**\
   Log in with the **Username** and **Password** from the table. In phpMyAdmin you can view and edit tables, run SQL commands and import or export data.

> [!TIP]
> If you want to back up the content of your database separately, export it as an SQL file via phpMyAdmin.
