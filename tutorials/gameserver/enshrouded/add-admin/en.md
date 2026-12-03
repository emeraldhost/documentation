---
slug: "add-admin"
language: "en"
title: "How to Add an Admin to Your Enshrouded Server"
description: "Add an admin on an Enshrouded server"
tags: []
date: "2026-04-11"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Admin"
sort: 1
related: ["gameserver/enshrouded/add-savegame", "gameserver/enshrouded/adjust-difficulty", "gameserver/enshrouded/change-server-password", "gameserver/enshrouded/control-automatic-updates"]
---

Enshrouded has no admin you enter by name or ID. Admin permissions are tied to **roles**: each role has its own permissions and its own password. Whoever enters the admin role's password when joining plays with that role's permissions. You set up the roles in the dashboard in the **Config Editor**; they are stored in the `userGroups` section of the `enshrouded_server.json` file.

> [!NOTE]
> Enshrouded has no separate server password or admin password. The role passwords are also the passwords for joining.

## Grant admin permissions

1. **Open the Config Editor**\
   Open your server's dashboard and navigate to the **Config Editor**.

2. **Open the roles**\
   Choose the category **Roles and passwords**. Under **Roles** you find the roles `Admin`, `Friend`, `Guest` and `Visitor` after the installation.

3. **Check the permissions of the Admin role**\
   All switches in the `Admin` role should be turned on: **Kick and ban**, **Open chests**, **Edit the world**, **Edit bases** and **Extend bases**.

4. **Set a password**\
   After the installation the **Password** field contains a placeholder such as `AdminXXXXXXXX`. Be sure to replace it with a password that only your admins know. Each role needs a different password. You can find more about this under [Change Server Password](/tutorials/gameserver/enshrouded/change-server-password).

5. **Save**\
   Save your changes. Enshrouded rewrites `enshrouded_server.json` itself when it shuts down, so the Config Editor stops a running server to save. How saving works is explained under [Use Config Editor](/tutorials/gameserver/use-config-editor).

> [!IMPORTANT]
> Never leave the **Password** field of the Admin role empty. A role without a password is open to everyone – any player who finds your server would get full admin permissions.

## Join as admin

1. **Join the server**\
   Connect to your server as described under [Join Server](/tutorials/gameserver/enshrouded/join-server).

2. **Enter the admin password**\
   Enter the password of the `Admin` role in the password prompt. The password you enter decides which role you are assigned to and which permissions you receive.

> [!TIP]
> If you set **Reserved slots** to `1` or higher for a role, that many slots stay free for this role. The server is shown as full to players of other roles as soon as they would take one of these slots. That way you can still join as an admin when your server is busy.

## Permissions of a role

| Field in the Config Editor | Key in the file | Meaning |
|-----|--------|---------|
| **Name** | `name` | Name of the role |
| **Password** | `password` | Password players use to join in this role |
| **Kick and ban** | `canKickBan` | Kick and ban players |
| **Open chests** | `canAccessInventories` | Open chests and storage in bases and take things out |
| **Edit the world** | `canEditWorld` | Terraforming and other interactions with the world outside of bases |
| **Edit bases** | `canEditBase` | Build, tear down and move things in bases |
| **Extend bases** | `canExtendBase` | Place Flame Altars and make bases bigger |
| **Reserved slots** | `reservedSlots` | Slots kept free for this role (`0` to `16`) |

These permissions only control bases, containers, the world outside of bases and moderation. Combat, looting, exploration and progress in the game world are explicitly allowed in the `Admin` and `Friend` roles.

## Create your own role

You can also create your own roles, for example a moderator role that may kick players but cannot place Flame Altars. To do so, add another entry under **Roles**, give it a **Name** such as `Moderator` and its own **Password**, and turn on the permissions you want. Up to 16 roles are possible in total.

> [!TIP]
> Give every role its own password. Only then is it unambiguous which permissions a player receives with their password.

> [!IMPORTANT]
> The `password` field at the very top of the file dates back to the time before roles and is not present after the installation. If a password is set there, the game creates a role called `default` from it that receives the permissions of the `Friend` role – no admin permissions and no kick/ban. Do not add this field and grant admin permissions exclusively through the roles.

> [!NOTE]
> When the server starts, the dashboard only rewrites the values `name`, `slotCount`, `queryPort` and `gameSettingsPreset`. Your roles stay untouched. If you prefer to edit `enshrouded_server.json` via [SFTP](/tutorials/gameserver/establish-sftp-connection), stop your server first, otherwise it overwrites your changes when it shuts down.

To learn what an admin with the **Kick and ban** permission can do in game, see [Kick & Ban Players](/tutorials/gameserver/enshrouded/kick-ban-players).
