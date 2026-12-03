---
slug: "change-server-password"
language: "en"
title: "How to Change the Server Password of Your Enshrouded Server"
description: "Change the server password on an Enshrouded server"
tags: []
date: "2026-05-29"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["enshrouded"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Server Password"
sort: 4
related: ["gameserver/enshrouded/add-savegame", "gameserver/enshrouded/adjust-difficulty", "gameserver/enshrouded/control-automatic-updates", "gameserver/enshrouded/create-backup"]
---

Enshrouded has no single server password. Passwords are tied to **roles**: each role has its own password and its own permissions. Players receive the permissions of the role whose password they enter. You change the passwords in the dashboard in the **Config Editor**.

## Change the password

1. **Open the Config Editor**\
   Open your server's dashboard and navigate to the **Config Editor**.

2. **Open the roles**\
   Choose the category **Roles and passwords**. Under **Roles** you see all roles of your server.

3. **Adjust the password**\
   Enter your new password in the **Password** field of the desired role. The password may be at most 64 characters long, and each role needs a different password.

4. **Save**\
   Save your changes. Enshrouded rewrites `enshrouded_server.json` itself when it shuts down, so the Config Editor stops a running server to save.

> [!IMPORTANT]
> After the installation the roles contain placeholders such as `AdminXXXXXXXX` or `FriendXXXXXXXX`. Replace them with your own passwords before you share your server.

## Roles after the installation

| Role | Permissions |
|-------|-------------|
| `Admin` | Full rights: kick/ban, open chests, edit the world and bases, extend bases |
| `Friend` | Open chests, edit the world and bases – but cannot extend bases or kick/ban |
| `Guest` | Can only edit the world |
| `Visitor` | No editing rights – can only join and look around |

To learn how to change a role's permissions or create your own roles, see [Add Admin](/tutorials/gameserver/enshrouded/add-admin).

## Change the password via SFTP

The roles are stored in the `userGroups` section of the `enshrouded_server.json` file in the main directory. Each role has a `password` field there:

```json
"userGroups": [
    {
        "name": "Admin",
        "password": "YOUR_ADMIN_PASSWORD",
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
> Stop your server before editing the file via [SFTP](/tutorials/gameserver/establish-sftp-connection). A running server overwrites your changes when it shuts down.

> [!TIP]
> Check the file with a JSON formatter like [JSONLint](https://jsonlint.com/) after editing – a single missing or extra comma is enough to make the server discard your new passwords.

> [!TIP]
> To make a role accessible without a password, leave the **Password** field empty. Players can then join that role without a password. Never do this for a role with admin permissions.
