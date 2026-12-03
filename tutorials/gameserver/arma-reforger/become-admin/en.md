---
slug: "become-admin"
language: "en"
title: "How to Become an Admin on an Arma Reforger Server"
description: "Become an admin on an Arma Reforger server"
tags: []
date: "2026-02-22"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["arma-reforger"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Become Admin"
sort: 4
related: ["gameserver/arma-reforger/add-mods", "gameserver/arma-reforger/add-savegame", "gameserver/arma-reforger/download-savegame", "gameserver/arma-reforger/kick-ban-players"]
---

There are two ways to get admin rights on your Arma Reforger server: via an admin password or via an entry in the admin list with your Steam64 ID or IdentityId.

## Set Admin Password

1. **Open the dashboard**\
   Open your server's dashboard.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Set the password**\
   Enter your desired password in the **Admin password** field.

4. **Restart the server**\
   Save the setting and restart your server.

> [!WARNING]
> The admin password must be at least 3 characters long (at most 64), must not contain spaces and must not consist of numbers, + and - only.

## Permanent Admins via Steam64 ID

Alternatively, you can permanently add players as admins so they don't need the admin password. You enter the player's SteamID64 or IdentityId.

1. **Open the dashboard**\
   Open your server's dashboard.

2. **Open the Config Editor**\
   Navigate to the **Config Editor** and switch to the **Players and permissions** area.

3. **Add admins**\
   Enter the SteamID64 or IdentityId in the **Admins without password** list and click **Add**. For more admins, repeat this step.

4. **Restart the server**\
   Save the setting and restart your server.

> [!TIP]
> You can find your Steam64 ID using our guide [Find your SteamID64](/tutorials/gameserver/steamid64-find-out). You can find more about the admin list under [Add Admin](/tutorials/gameserver/arma-reforger/add-admin).

## Log In as Admin In-Game

1. **Open chat**\
   Join your server and open the chat with the `/` key.

2. **Enter command**\
   Enter the following command:

    ```text
    #login YourAdminPassword
    ```

3. **Confirm login**\
   A confirmation message will appear upon successful login.

> [!NOTE]
> Use `#logout` to log out from admin status. Use `#roles` to check which permissions you currently have.

## Useful Admin Commands

| Command | Description |
|---------|-------------|
| `#login <password>` | Log in as admin |
| `#logout` | Log out from admin status |
| `#roles` | Show current permissions |
| `#players` | List all players with IDs |
| `#id` | Show your own player ID |
| `#restart` | Restart the running scenario |
| `#shutdown` | Shut down the server |
