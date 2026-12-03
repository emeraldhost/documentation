---
slug: "join-server"
language: "en"
title: "How to Join Your Space Station 14 Server"
description: "Join a Space Station 14 server"
tags: []
date: "2026-07-30"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["space-station-14"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Join Server"
sort: 3
related: ["gameserver/space-station-14/add-admin", "gameserver/space-station-14/create-backup", "gameserver/space-station-14/kick-ban-players"]
---

Space Station 14 is played exclusively through the official **SS14 launcher**. There is no way to join via Steam or an in-game connection window. The launcher offers two options: the server list or a direct connection via **Direct Connect To Server**.

## Find connection details

> [!IMPORTANT]
> You can find the IP address and the **port** of your server in the **dashboard** of your server. Space Station 14 uses the same port number for the game and for the status query, there is no separate Query Port. Always enter the values shown there in the launcher and do not rely on the default port `1212`.

## Connect directly

A direct connection is the most reliable way onto your server, because it does not depend on whether your server shows up in the public server list.

1. **Start the launcher**\
   Start the SS14 launcher and sign in with your SS14 account.

2. **Open the direct connection**\
   Click on **Direct Connect To Server**.

3. **Enter the server address**\
   Enter the IP address and the port of your server, separated by a colon:

   ```text
   <IP address>:<Port>
   ```

   > [!NOTE]
   > You do not have to specify a scheme – the launcher automatically adds `ss14://`. If your server runs behind HTTPS, you can prefix `ss14s://` instead. An IPv6 address has to be written in square brackets, for example `[fd11:5ee:beef::1]`.

4. **Connect**\
   Confirm your input. The launcher automatically downloads the matching client content of your server and starts the game.

5. **Save the server**\
   With **Add Favorite** you store the server permanently in the launcher and do not have to type the address again.

## Via the server list

Whether your server shows up in the public server list (hub) is set in the **Config Editor**. After installation the listing is **on**.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Check the listing**\
   In the **General** section, check that the **Show on the hub** switch is on. The hub rules of Space Wizards then apply.

   Optionally enter comma-separated tags in the **Hub tags** field that players can filter by on the hub, for example `lang:de,region:eu_w,rp:low`. You add a link to your Discord in **Expert mode** in the **Discord link** field.

4. **Restart the server**\
   Save the setting and restart your server.

5. **Search for the server**\
   Search for the name of your server in the server list of the launcher.

> [!IMPORTANT]
> On every server start the dashboard writes the **Show on the hub** switch as `advertise` into the `[hub]` section of the `server_config.toml`. If you change `advertise` directly in the file, the value is overwritten on the next start.

> [!WARNING]
> **Server does not appear in the list**\
> If the server console shows a message such as `[ERRO] hub: Error status while advertising server: [UnprocessableEntity] "Unable to contact status address"`, the hub could not reach your server. In that case check whether your server is running. Until that is sorted out you can always reach your server through the direct connection.

## Which ports does Space Station 14 use?

> [!NOTE]
> A Space Station 14 server uses one port number for two protocols:
>
> | Protocol | Purpose |
> |----------|---------|
> | UDP | Transfer of the game data (configuration value `port` in the `[net]` section) |
> | TCP | Status interface that the launcher and the server list query. Without its own value for `bind` in the `[status]` section it automatically uses the same port number as the game. |
>
> The address you enter in the launcher first contacts the status interface. The launcher derives the UDP game connection from it. EmeraldHost sets the port: the dashboard writes it as `port` into the `server_config.toml` on every start, you cannot change it.
