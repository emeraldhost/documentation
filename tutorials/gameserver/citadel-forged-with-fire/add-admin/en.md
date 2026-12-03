---
slug: "add-admin"
language: "en"
title: "How to Add an Admin to Your Citadel Forged with Fire Server"
description: "Add an admin to a Citadel Forged with Fire server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["citadel-forged-with-fire"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Add Admin"
sort: 1
related: ["gameserver/citadel-forged-with-fire/add-savegame", "gameserver/citadel-forged-with-fire/create-backup", "gameserver/citadel-forged-with-fire/download-savegame", "gameserver/citadel-forged-with-fire/join-server"]
---

Citadel Forged with Fire offers two ways to admin rights:

- **Admin password**: whoever logs in with this password in the game has admin rights. You simply share the password with the people who should get admin rights.
- **Admin list**: players whose SteamID64 is on the **Admins** list are admins without needing the password.

> [!IMPORTANT]
> After the installation, the placeholder `BitteAendereMich` is set as the admin password. Make sure to change it before your server is publicly reachable – otherwise anyone who knows the placeholder can grant themselves admin rights.

## Set the admin password

1. **Open the dashboard**\
   Open the **dashboard** of your server and switch to the **Config Editor**.

2. **Enter the password**\
   In the **Server** section, enter your desired password in the **Admin password** field. Spaces and the characters `"` and `\` are not allowed, and the field must not be empty.

3. **Restart the server**\
   Click **Review and save** and choose **Restart** so the new password is applied.

> [!CAUTION]
> **Only set the password in the dashboard**\
> The admin password is stored in `Game.ini` in the section `[/script/citadel.socialmanager]` under the value `Password=`. The dashboard rewrites this value from the **Admin password** field on every server start. A change made directly in the file or in the game via `/admin_update <new password>` is therefore overwritten again after the next restart.

## Add players to the admin list

1. **Open the Config Editor**\
   Open the dashboard of your server, switch to the **Config Editor** and there to the **Players and permissions** section.

2. **Add the player**\
   In the **Player lists** group, enter the player's [SteamID64](/tutorials/gameserver/steamid64-find-out) in the **Admins** list and click **Add**. The list only accepts the SteamID64: 17 digits, starting with `7656119`.

3. **Restart the server**\
   Restart your server. Changes to the player lists apply after the next restart.

The dashboard writes the entries as `AdminSteamIDs=` to the `[/script/citadel.socialmanager]` section of `Game.ini`.

> [!TIP]
> The same group also holds the **Whitelist** list: as soon as someone is listed there, only these players may join. Add yourself as well in that case.

> [!WARNING]
> As soon as at least one player is on the **Admins** list, the game turns off the login via admin password. Then only use the list.

> [!WARNING]
> Anyone who knows the admin password has full admin rights on your server – including commands to kick, ban and delete characters. Only share it with people you trust, and use a different password than the join password of your server.

## Log in as an admin

1. **Join the server**\
   Join your server. See [Join Server](/tutorials/gameserver/citadel-forged-with-fire/join-server) for how to find it.

2. **Open the chat**\
   Open the chat window in the game.

3. **Log in**\
   Enter the following command together with your admin password:

   ```text
   /admin_login <password>
   ```

   > [!NOTE]
   > The command `/iamgod <password>` does the same thing – it is just an alternative name for the same command.

4. **Use your rights**\
   The admin commands are now available to you, for example `/who` for a list of all logged-in players.

## Give up admin rights

If you want to drop your admin rights for the current session, enter the following in the chat:

```text
/admin_logout
```

> [!NOTE]
> Admin rights apply per session. After a lost connection or a server restart you have to log in again with `/admin_login`.

## Use the Remote Console in the browser

As an alternative to the in-game chat you can run admin commands through the built-in Remote Console in your browser – handy when you are not in the game right now.

> [!CAUTION]
> **Allocate an additional port**\
> The Remote Console needs its **own port** that is neither the game port nor the query port. You can see which ports are assigned to your server under **Additional Ports** in the **Overview** of the dashboard. Without an allocated port the interface is not reachable from the outside.

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open Game.ini**\
   Open the following file:

   ```text
   /Citadel/Saved/Config/WindowsServer/Game.ini
   ```

4. **Add the section**\
   Add the following section and set the free additional port from your dashboard as `WebServerPort`:

   ```ini
   [/script/citadel.remoteconsole]
   WebServerPort=<additional port>
   WebServerUsername=<username>
   WebServerPass=<password>
   ```

5. **Start the server**\
   Save the file and start your server.

6. **Open the interface**\
   Open the IP address of your server together with the configured port in your browser:

   ```text
   http://<server IP>:<port>
   ```

   Log in with the credentials you set above. Use `list` or `help` to show the available commands.

> [!WARNING]
> If you do not set any credentials, the defaults built into the server apply. Therefore always set your own username and password before you expose the port.

> [!NOTE]
> **The configuration file looks cleaned up**\
> Your server rewrites `Game.ini` when it stops and leaves out lines whose value matches the game's default. That is normal and not an error – your own entries are kept.

> [!NOTE]
> **Where is the configuration?**\
> The configuration files of your server are located in the folder `/Citadel/Saved/Config/WindowsServer/`. You change most settings of `Game.ini`, such as the server name, maximum players and game rates, more conveniently in the dashboard in the **Config Editor**.

> [!TIP]
> To learn which commands are available to you as an admin and how to remove players, see [Kick & Ban Players](/tutorials/gameserver/citadel-forged-with-fire/kick-ban-players).
