---
slug: "setup-bluemap"
language: "en"
title: "How to Set Up BlueMap on a Minecraft Java Edition Server"
description: "Set up BlueMap on a Minecraft Java Edition server"
tags: []
date: "2026-04-17"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Set Up BlueMap"
sort: 1
related: ["gameserver/minecraft/use-tp-command", "gameserver/minecraft/addons/link-java-with-bedrock", "gameserver/minecraft/addons/setup-dynmap", "gameserver/minecraft/addons/setup-plasmo-voice"]
---

BlueMap creates a 3D web map of your Minecraft server that you can view in a browser. The map is rendered as a textured mesh and allows you to fly through the world with a camera.

> [!WARNING]
> BlueMap requires its **own port** for the web server. Do **not** use your server's default port!

## Step 1: Install the mod or plugin

1. **Download mod or plugin**\
   Download [BlueMap](https://modrinth.com/plugin/bluemap) for your server version.
   - For **Fabric/Forge**: Download the mod version and place it in the `mods` folder.
   - For **Paper/Spigot/Bukkit**: Download the plugin version and place it in the `plugins` folder.

   Alternatively, search for BlueMap on the **Plugins & Mods** page in your server's dashboard and install it there directly (see [Install Plugins](/tutorials/gameserver/minecraft/install-plugins) and [Install Mods](/tutorials/gameserver/minecraft/install-mods)).

   !["Plugins" page with the search for BlueMap (1) and the "Install" button of the BlueMap result (2)](images/01-bluemap-suchen.en.webp)

2. **Restart server**\
   Restart your server so the config files are created.

## Step 2: Choose a free port

1. **Open network page**\
   In the sidebar of your dashboard, click **Network**.

2. **Choose a port**\
   In the **Free-to-use ports** section, choose a port and note it down. Do not pick a tile with the **Connection port** badge, your players connect through it. No firewall whitelisting is required. If the section is missing, your server has no additional ports assigned. In that case, open a [support ticket](/tutorials/general/create-support-ticket).

   !["Network" page, "Free-to-use ports" section with two additional ports, the port 169.254.169.254:25570 is highlighted](images/02-freier-port.en.webp)

> [!WARNING]
> Do **not** use any port from the **Game ports** section, including the **Game port**! BlueMap requires a separate port. Learn more in [Understand Network and Ports](/tutorials/gameserver/understand-network-and-ports).

## Step 3: Configure the config file

1. **Open config file**\
   Navigate to the BlueMap webserver config in the **File Manager**.
   - **Fabric/Forge**: `config/bluemap/webserver.conf`
   - **Paper/Spigot/Bukkit**: `plugins/BlueMap/webserver.conf`

2. **Find port line**\
   Open the file and look for the line:

   ```text
   port: 8100
   ```

3. **Replace port**\
   Replace `8100` with your chosen port from Step 2.

   ```text
   port: YOUR_PORT
   ```

4. **Save changes**\
   Save the file.

   ![BlueMap webserver.conf in the "Edit File" dialog with the line port: 25570, the "Save" button is highlighted](images/03-webserver-conf.en.webp)

5. **Allow the download**\
   In the same folder, open `core.conf` and change `accept-download: false` to `accept-download: true`. Save this file as well. Without this setting, BlueMap does not render a map.

## Step 4: Restart the server

1. **Restart server**\
   Restart your server for the changes to take effect.

2. **Open the map**\
   Open the web map in your browser at:

   ```text
   http://YOUR_SERVER_IP:YOUR_PORT
   ```

> [!TIP]
> On first start, BlueMap renders the entire world. Depending on world size, this can take many hours. In `core.conf` you can adjust the render performance if your server gets too loaded.
