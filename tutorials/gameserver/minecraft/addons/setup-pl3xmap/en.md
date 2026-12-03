---
slug: "setup-pl3xmap"
language: "en"
title: "How to Set Up Pl3xMap on a Minecraft Java Edition Server"
description: "Set up Pl3xMap on a Minecraft Java Edition server"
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
short_title: "Set Up Pl3xMap"
sort: 3
related: ["gameserver/minecraft/addons/setup-dynmap", "gameserver/minecraft/addons/setup-plasmo-voice", "gameserver/minecraft/addons/setup-simple-voice-chat", "gameserver/minecraft/addons/setup-squaremap"]
---

Pl3xMap creates a lightweight web map of your Minecraft server in the vanilla rendering style. You can open the map directly in a browser.

> [!WARNING]
> Pl3xMap requires its **own port** for the web server. Do **not** use your server's **Game port**!

> [!NOTE]
> Pl3xMap only works with **Paper** or **Purpur** servers. It does not run on Vanilla, Spigot, Forge or Fabric servers.

## Step 1: Install the plugin

1. **Install plugin**\
   The easiest way to install Pl3xMap is through the **Plugins & Mods** page in your dashboard. Search for Pl3xMap there and click **Install**. To learn exactly how, see [Install Plugins](/tutorials/gameserver/minecraft/install-plugins).

   !["Plugins" page with the search term Pl3xMap in the "Search" field (1), the source Modrinth is chosen, the "Install" button of the Pl3xMap plugin (2)](images/01-pl3xmap-suchen.en.webp)

   Alternatively, download [Pl3xMap](https://modrinth.com/plugin/pl3xmap) for your server version yourself and place the `.jar` file into the `plugins` folder.

2. **Restart server**\
   Restart your server so the config files are created.

## Step 2: Find a free port

1. **Open network section**\
   In your dashboard, click **Network** in the sidebar. There you will find an overview of all ports of your server.

2. **Choose a port**\
   Choose a port in the **Free-to-use ports** area and note it down. The tiles there are called **Additional port**. No firewall whitelisting is required.

   !["Network" page with the game port 169.254.169.254:25565 and three "Additional port" tiles under "Free-to-use ports", the tile 169.254.169.254:25570 is highlighted](images/02-freier-port.en.webp)

> [!WARNING]
> Do **not** use a port from the **Game ports** area! Your game uses these ports itself. Pl3xMap requires a separate port.

> [!NOTE]
> If the **Free-to-use ports** area is missing, no additional ports are allocated to your server. In that case, contact us through a [support ticket](/tutorials/general/create-support-ticket). To learn more about the ports, see [Understand network and ports](/tutorials/gameserver/understand-network-and-ports).

## Step 3: Configure the config file

1. **Open config file**\
   In your dashboard, click **File Manager** in the sidebar and open the file `plugins/Pl3xMap/config.yml`. To learn how the file manager works, see [Use File Manager](/tutorials/gameserver/use-file-browser).

2. **Find port section**\
   Look for the `internal-webserver` section:

   ```yaml
   settings:
     internal-webserver:
       enabled: true
       bind: 0.0.0.0
       port: 8080
   ```

3. **Replace port**\
   Replace `8080` with your chosen port from Step 2.

4. **Save changes**\
   Save the file.

   !["Edit File" dialog with the Pl3xMap config.yml, the line port: 25570 under internal-webserver (1) and the "Save" button (2) are highlighted](images/03-pl3xmap-config.en.webp)

## Step 4: Restart the server

1. **Restart server**\
   Restart your server for the changes to take effect.

2. **Open the map**\
   Open the web map in your browser. Clicking the port's tile on the **Network** page copies the address as `address:port`. Put `http://` in front of it in your browser:

   ```text
   http://YOUR_SERVER_ADDRESS:YOUR_PORT
   ```
