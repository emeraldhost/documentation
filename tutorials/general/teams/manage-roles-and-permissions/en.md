---
slug: "manage-roles-and-permissions"
language: "en"
title: "How to Manage Roles and Permissions in Your Team"
description: "Understand team roles, create your own roles, grant permissions and give members a different role"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Manage Roles and Permissions"
sort: 2
related: ["general/teams/create-and-switch-teams", "general/teams/leave-or-delete-team", "general/teams/transfer-services"]
---

Every member of your team has a **role**. A role is a bundle of permissions and defines what the member may do with the team's servers and domains. In this guide you learn which roles exist, how to create your own roles and what every single permission means.

## Understand roles and rank

Every new team starts with four roles:

| Role | Permissions |
| --- | --- |
| **Owner** | All permissions in every area. The role can neither be edited nor deleted. |
| **Admin** | All permissions except those only the owner has. |
| **Moderator** | Manage servers, e.g. console, file browser, backups and worlds, but not start or stop them, and nothing that costs money or changes the team itself. |
| **User** | View servers and domains, view metrics and use tickets. This is the default role for new members and cannot be deleted. |

Which permissions Moderator and User have at the start is listed under [Default permissions of the roles](#default-permissions-of-the-roles).

The order of the roles sets their **rank**. This leads to these rules:

- You can only edit, move, delete and assign roles ranked below your own.
- You can only change or remove members ranked below you. Only someone ranked above you can change your own role.
- No one can change the owner or remove them from the team.
- You can only grant permissions you hold yourself.

## Open Manage Roles

The owner and every member with the **Manage & Assign Roles** permission can manage roles. You reach the **Manage Roles** dialog in several ways:

- In the left sidebar, open **My Teams** and click **Roles** on the current team.
- Under **Other Teams**, click the menu (**⋮**) of a team and select **Roles**.
- If you are in several teams, open the team menu in the left sidebar, hover over the gear icon and select **Roles**.

The dialog lists all roles in their order on the left and the settings of the selected role on the right.

## Create your own role

1. **Add a role**\
   In the **Manage Roles** dialog, click **Create Role**. A new role named "New Role" appears.

   !["Manage Roles" dialog with the role list on the left and the "Create Role" button highlighted](images/01-rolle-erstellen.en.webp)

2. **Name it**\
   Enter a name with 2 to 50 characters under **Name**, e.g. "Builder".

3. **Turn on permissions**\
   Under **Permissions**, the permissions are sorted by area: **Gameserver**, **VPS**, **TeamSpeak**, **Domains** and **General**. Turn on the permissions you want one by one, or use **All on** and **All off** for a whole group.

4. **Save**\
   Click **Save**.

> [!NOTE]
> In the Gameserver, VPS, TeamSpeak and Domains areas, every permission first needs the permission to open (**Open Server** or **Open Domain**). If it is missing, the dialog shows "Turn on … first." Without this permission a server stays in the list but cannot be opened.

You cannot turn on permissions you do not have yourself. The dialog marks them with "You don't have this permission yourself." Permissions marked **Team owner only** cannot be turned on for any role.

## Change the permissions of a role

1. **Select the role**\
   Click the role on the left of the **Manage Roles** dialog.

2. **Adjust name and permissions**\
   Change the **Name** or turn permissions on and off under **Permissions**. Roles with unsaved changes get a small dot. You can edit several roles one after the other.

3. **Save**\
   Click **Save**. All changed roles are saved at once.

   !["Manage Roles" dialog with the Moderator role selected: "Name" field (1), under "Permissions" in the Gameserver area the just switched on "Start & Stop" permission (2) and the "Save" button (3)](images/02-name-und-rechte-anpassen.en.webp)

If you close the dialog with unsaved changes, the dashboard asks "Discard changes?". With **Discard** the changes are lost.

## Change the order

Drag a role to the position you want in the list and click **Save**. The owner always stays at the top, the default role always at the bottom. You cannot move roles ranked at or above your own level.

## Delete a role

1. **Select delete**\
   In the **Manage Roles** dialog, click the trash icon next to the role.

2. **Confirm**\
   Confirm with **Delete Role** in the **Delete Role** dialog and then click **Save**.

Members with this role are reassigned to the default role. The **Owner** role and the default role (marked **Default**) cannot be deleted.

## Give a member a different role

1. **Open Members**\
   Open **My Teams** and click **Members** on the current team. For a team under **Other Teams**, you find **Members** in the menu (**⋮**) of its card. The members are grouped by role.

2. **Select the member**\
   Click the member. On the right you see their role and, under **Permissions**, which permissions they hold.

3. **Choose the role**\
   Pick the new role under **Role**. The new permissions apply immediately.

   !["Members" dialog with the member emma selected (1) and the "Role" picker (2)](images/03-rolle-waehlen.en.webp)

If you only see the role with a lock notice instead of the selection, the member is ranked at or above your level or you lack the **Manage & Assign Roles** permission.

## All permissions at a glance

The "Note" column shows the warning the dialog displays for risky permissions and whether a permission belongs to the owner alone.

### Gameserver

| Permission | What it allows | Note |
| --- | --- | --- |
| **Open Server** | Open the server's page. Basis for all other game server permissions. | |
| **Start & Stop** | Start, stop and restart the server and set up hibernation. | |
| **Console: Send Commands** | Send commands to the server. Anyone who may open the server can read along. | **Full game access** |
| **Change Display Name** | Change the name the server has in the dashboard. Nothing changes in the game. | |
| **File Browser** | View, upload, edit and delete server files in the browser. | **Full file access** |
| **View SFTP Credentials** | See the SFTP credentials. The password applies to all game servers in the team. | **Full file access** |
| **Reset SFTP Password** | Generate a new SFTP password. The old one then stops working for all game servers in the team. | **Affects the whole team** |
| **Backups** | Create, restore and delete backups. | **Can delete data** |
| **Databases** | Create and delete MySQL databases. | **Can delete data** |
| **Config Editor** | Change settings like game mode or player count without opening files. | |
| **Worlds** | View, switch, create, upload, download and delete worlds and saves. | **Can delete data** |
| **Manage Players** | View, kick and ban players and maintain lists like whitelist or admins. | |
| **Game Instances** | Create, rename, switch and delete more instances with their own worlds. | **Can cost money**, **Team owner only** |
| **View Network** | View the server's IP address and ports. | |
| **Metrics** | View the history of CPU, RAM and players. | |
| **Scheduled Tasks** | Set up automatic tasks, e.g. daily restarts or backups. | |
| **Reinstall Server** | Completely reinstall the server. Worlds, configs and plugins are deleted. | **Can delete data** |
| **Change Version** | Change the Minecraft version, server software or Java version. | **Can delete data** |
| **Plugins & Mods** | Search and install Minecraft plugins and mods. Minecraft Java Edition only. | |
| **Modpacks** | Search and install Minecraft modpacks. Minecraft Java Edition only. | **Can delete data** |
| **Manage Addons** | Add or remove paid addons like extra storage. | **Costs money**, **Team owner only** |

### VPS

| Permission | What it allows | Note |
| --- | --- | --- |
| **Open Server** | Open the server's page. Basis for all other VPS permissions. | |
| **Start & Stop** | Start, stop and restart the server. | |
| **VNC Console** | Access the server's screen directly, even when SSH does not work. | **Full server access** |
| **Change Display Name** | Change the name the server has in the dashboard. | |
| **Backups** | Create, restore and delete backups. | **Can delete data** |
| **Team SSH Keys** | Share SSH keys with the whole team and remove them from servers. | |
| **ISO Images** | Insert and eject installation media. | |
| **Network & rDNS** | View IP addresses and change the reverse name of the IP (rDNS). | |
| **Firewall** | View and change the server's firewall rules. | |
| **View and Reset Root Password** | View the root password and generate a new one. The old one then stops working. | |
| **Metrics** | View the history of CPU, RAM and network. | |
| **Scheduled Tasks** | Set up automatic tasks, e.g. daily restarts. | |
| **Reinstall Server** | Completely reinstall the server. All data is deleted. | **Can delete data** |
| **Change CPU Type** | Set which processor features the server can use. The server restarts. | |
| **Manage Addons** | Add or remove paid addons like extra storage. | **Costs money**, **Team owner only** |

### TeamSpeak

| Permission | What it allows | Note |
| --- | --- | --- |
| **Open Server** | Open the server's page with the channel viewer. Basis for all other TeamSpeak permissions. | |
| **Start & Stop** | Start, stop and restart the server. | |
| **TeamSpeak Settings** | Change the server name shown in TeamSpeak, the password and the slots. | |
| **Change Display Name** | Change the name the server has in the dashboard. | |
| **Backups** | Create, restore and delete backups. | **Can delete data** |
| **Privilege Keys (Tokens)** | Create keys that give users permissions in TeamSpeak, including admin permissions. | **Grants admin rights** |
| **Bans** | View banned users and lift bans. | |
| **Metrics** | View the history of used slots and connection quality. | |
| **Scheduled Tasks** | Set up automatic tasks, e.g. daily restarts. | |
| **Reinstall Server** | Completely reinstall the server. Channels, permissions and settings are deleted. | **Can delete data** |
| **Manage Addons** | Add or remove paid addons. | **Costs money**, **Team owner only** |

### Domains

| Permission | What it allows | Note |
| --- | --- | --- |
| **Open Domain** | Open the domain's page. Basis for all other domain permissions. | |
| **DNS Records** | Set where the domain points and connect a server to the domain. | |
| **Redirects** | Create, edit and delete URL redirects. | |
| **Nameservers** | Change the domain's nameservers. | |
| **Retrieve Auth Code for Provider Transfer** | Retrieve the code that lets the domain move to another provider. | **Domain can move**, **Team owner only** |
| **Transfer Domain** | Move the domain to another team or transfer it to another user. | **Hands over the domain**, **Team owner only** |

### General

| Permission | What it allows | Note |
| --- | --- | --- |
| **Order for the Team** | Order new servers and domains for the team and request trial servers. | **Costs money**, **Team owner only** |
| **Renew Servers & Domains** | Renew servers and domains, restore expired ones and switch automatic renewal. | **Costs money**, **Team owner only** |
| **Change Resources** | Book more or less performance, switch the class or convert a trial server. | **Costs money**, **Team owner only** |
| **Subdomains** | Create or delete a free address for servers. Applies to all servers in the team. | |
| **Transfer Server** | Move a server to another team or transfer it to another user. | **Hands over the server**, **Team owner only** |
| **View Tickets** | View your own tickets and those shared with the team. | |
| **Create Tickets** | Create new support tickets on behalf of the team. | |
| **Reply & Close** | Reply to tickets and close your own tickets. | |
| **Invite Members** | Invite new members via email. | **Grants team access** |
| **Remove Members** | Remove existing members from the team. | |
| **Manage & Assign Roles** | Create, edit, sort, delete and assign roles, always below your own role. | **Grants permissions** |
| **Team Settings** | Change the team name and avatar. | |
| **View Team Activity** | View the team's activity history. The history cannot be opened in the dashboard yet. | |

## Permissions only the owner has

These permissions are tied to the owner. You cannot give them to any other role, not even Admin:

- **Order for the Team**
- **Renew Servers & Domains**
- **Change Resources**
- **Game Instances**
- **Manage Addons** (game server, VPS and TeamSpeak)
- **Retrieve Auth Code for Provider Transfer**
- **Transfer Server**
- **Transfer Domain**

This way no costs arise for the team without the owner knowing, and no server or domain leaves the team without them.

## Default permissions of the roles

This is how Moderator and User are set up when a team is created. You can adjust both roles at any time.

- **Moderator**\
  Gameserver: **Open Server**, **Console: Send Commands**, **File Browser**, **Backups**, **Databases**, **Config Editor**, **Worlds**, **Metrics**, **Scheduled Tasks**, **Manage Players**. VPS: **Open Server**, **VNC Console**, **Backups**, **Metrics**. TeamSpeak: **Open Server**, **TeamSpeak Settings**, **Backups**, **Metrics**. Domains: **Open Domain**, **DNS Records**. General: **Subdomains**, all three ticket permissions and **View Team Activity**.
- **User**\
  **Open Server** and **Metrics** for game servers, VPS and TeamSpeak, **Open Domain** and all three ticket permissions.

> [!WARNING]
> Permissions like **File Browser**, **View SFTP Credentials** or **VNC Console** give full access to your servers' data. Only grant them to people you trust. The SFTP password applies to all game servers in the team.

> [!TIP]
> To remove a member or leave a team, see [Leave a team, remove a member or delete a team](/tutorials/general/teams/leave-or-delete-team).

If something does not work, [open a support ticket in the dashboard](/tutorials/general/create-support-ticket).
