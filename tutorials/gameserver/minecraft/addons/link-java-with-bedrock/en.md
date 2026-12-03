---
slug: "link-java-with-bedrock"
language: "en"
title: "How to Enable Bedrock Crossplay on a Minecraft Java Edition Server"
description: "Enable crossplay on a Minecraft Java Edition server"
tags: []
date: "2025-08-09"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Link Java with Bedrock"
sort: 8
related: ["gameserver/minecraft/upload-world", "gameserver/minecraft/use-tp-command", "gameserver/minecraft/addons/setup-bluemap", "gameserver/minecraft/addons/setup-dynmap"]
---

With the **GeyserMC** and **Floodgate** plugins, Minecraft Bedrock Edition players (smartphone, console, Windows) can play on your Java server, even without a Java account.

> [!WARNING]
> GeyserMC requires its **own port** from the **Free-to-use ports** section. Do **not** use your server's **Game port**.

## Step 1: Install the plugins

1. **Download the plugins**\
   Download the **Spigot** version of [GeyserMC](https://geysermc.org/download?project=geyser) and [Floodgate](https://geysermc.org/download?project=floodgate).

2. **Upload the plugins**\
   Upload both files to the `plugins` folder. If you don't see the folder, start your server once to create it.

   ![File browser in the plugins folder with the uploaded files floodgate-spigot.jar and Geyser-Spigot.jar, both highlighted](images/01-plugins-hochladen.en.webp)

3. **Restart the server**\
   Restart your server so the config files are created.

> [!TIP]
> Instead of uploading the files yourself, you can also search for and install GeyserMC and Floodgate in the dashboard on the **Plugins & Mods** page. You can find out how in [Install plugins](/tutorials/gameserver/minecraft/install-plugins).

> [!NOTE]
> If your server does **not** run on the current Minecraft version, additionally install [ViaVersion](https://www.spigotmc.org/resources/viaversion.19254/) so newer Bedrock clients can join.

## Step 2: Choose a free port

1. **Open network**\
   Open your server's dashboard and click **Network** in the left sidebar. The page shows all ports allocated to your server.

2. **Choose a port**\
   In the **Free-to-use ports** section, choose a port and note it down. You can use these ports for TCP and UDP, no firewall whitelisting is required. Clicking a tile copies the address with its port.

   !["Network" page with the sections "Game ports" and "Free-to-use ports", the tile with 169.254.169.254:25570 is highlighted](images/02-freier-port.en.webp)

> [!WARNING]
> Do **not** use a port from the **Game ports** section, including your server's **Game port**. Your game uses these ports itself. If you use other plugins with their own port (e.g. [Simple Voice Chat](/tutorials/gameserver/minecraft/addons/setup-simple-voice-chat)), each one needs its own port.

> [!NOTE]
> If the **Network** entry is grayed out, you are missing the **View Network** permission in your team. If you see no **Free-to-use ports** section, no additional ports are allocated to your server.

## Step 3: Configure GeyserMC

1. **Open the config**\
   In the **File Manager**, open the file `plugins/Geyser-Spigot/config.yml`.

2. **Enter the port**\
   In the `bedrock:` section, find the `port:` line and enter your chosen port from step 2:

   ```yaml
   bedrock:
     port: YOUR_PORT
   ```

3. **Check the auth type**\
   In the `java:` section, find the `auth-type:` line and make sure it is set to `floodgate`:

   ```yaml
   java:
     auth-type: floodgate
   ```

4. **Save the changes**\
   Save the file.

   !["Edit File" dialog with the Geyser config.yml: port: 25570 under bedrock and auth-type: floodgate under java, the "Save" button is highlighted](images/03-geyser-config.en.webp)

> [!TIP]
> You can leave the remaining settings at their defaults: `address: 0.0.0.0` and `clone-remote-port: false` are already correct.

## Step 4: Allow chat for Bedrock players

1. **Open the Config Editor**\
   Click **Config Editor** in the left sidebar and switch to **Expert mode**.

2. **Turn off secure chat profiles**\
   In the **Players and access** group, turn off the **Secure chat profiles** setting (`enforce-secure-profile`). Otherwise Bedrock players cannot chat.

   ![Config editor in expert mode, search "Secure chat profiles", "Players and access" card: the "Secure chat profiles" switch, turned off, is highlighted](images/04-signierter-chat.en.webp)

3. **Save and restart**\
   Click **Review and save**. If your server is running, the **Save changes** dialog opens: leave **Restart** selected and confirm with **Stop, save and start**. If your server is stopped, the change is saved directly; start it afterwards. All changes take effect on start, including those from step 3.

> [!NOTE]
> Your server overwrites `server.properties` when it stops. So do not change the value in the **File Manager** while the server is running; use the **Config Editor** instead, which stops the server to save.

## Step 5: Connect from Bedrock

1. **Add the server**\
   Start Minecraft Bedrock Edition, click **Play**, switch to the **Servers** tab and select **Add Server**.

2. **Enter the connection details**\
   Enter your server's IP address as the **server address** and replace the pre-filled port `19132` with **your chosen port** from step 2.

3. **Connect**\
   Save the server and connect.

> [!NOTE]
> Bedrock players appear on the server with a `.` in front of their name by default. This avoids conflicts with Java accounts.

> [!TIP]
> **Test the connection**\
> In the server console you can run `geyser connectiontest <server-ip> <port>` to check whether your Bedrock port is reachable.

> [!WARNING]
> **Note for existing setups**\
> Older guides instructed copying the `key.pem` file from the Floodgate folder into the Geyser folder. This is **no longer necessary**. Delete any existing copy there, as it can cause connection errors.
