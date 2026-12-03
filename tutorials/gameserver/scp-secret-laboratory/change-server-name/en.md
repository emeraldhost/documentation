---
slug: "change-server-name"
language: "en"
title: "How to Change the Server Name on Your SCP: Secret Laboratory Server"
description: "Change the server name on a SCP: Secret Laboratory server"
tags: []
date: "2026-10-02"
visibility: "public"
updated: "2026-12-03"
cta: "gameserver"
product_keys: ["scp-secret-laboratory"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Change Server Name"
sort: 18
related: ["gameserver/scp-secret-laboratory/set-up-server-info", "gameserver/scp-secret-laboratory/get-server-verified", "gameserver/scp-secret-laboratory/edit-config-files", "gameserver/scp-secret-laboratory/change-max-players"]
---
The server name is the name under which your server is shown in the public SCP: Secret Laboratory server list. You set it in the dashboard in the **Config Editor** in the **Server name** field. The field writes the `server_name` key to the `config_gameplay.txt` file.

## Change the server name

1. **Open the Config Editor**\
   Open the dashboard of your server and navigate to the **Config Editor**.

2. **Enter the server name**\
   In the **General** section, replace the placeholder `My Server Name` in the **Server name** field with the name you want for your server, e.g.:

   ```text
   Emerald Community | Vanilla
   ```

3. **Save and restart**\
   Click **Review and save** and choose **Restart**. The new name takes effect after the start.

> [!TIP]
> Alternatively, you can change the `server_name` key directly in the file `/.config/SCP Secret Laboratory/config/<Port>/config_gameplay.txt` via SFTP. Replace `<Port>` with the game port shown under **Overview** in the dashboard. How this works is shown in [Edit configuration files](/tutorials/gameserver/scp-secret-laboratory/edit-config-files).

> [!NOTE]
> Your server – and therefore its name – only appears in the public server list if it has been verified by Northwood. Without verification, players join via Direct Connect, see [Join the server](/tutorials/gameserver/scp-secret-laboratory/join-server).

> [!TIP]
> According to Northwood's [official verification guide](https://techwiki.scpslgame.com/books/server-guides/page/4-how-do-i-verify-my-server-a-step-by-step-guide), the server name supports a limited subset of Unity rich text: color tags with hex codes (no color names such as `red`), `<b>` (bold), `<i>` (italics), `<u>` (underline) and `<s>` (strikethrough), e.g. `<color=#50C878>Emerald Community</color>`. You can only see how the formatting looks in the server list – so only once your server is verified. Check how it looks after the restart. How to nest tags correctly is shown in the [Set up server info](/tutorials/gameserver/scp-secret-laboratory/set-up-server-info#formatting-with-rich-text-tags) guide. The other tags from the table there – e.g. `<size>`, `<align>`, `<mark>`, `<link>` and color names – do not apply to the server name.

## Customize the player list title

You set the title above the in-game player list in the **Config Editor** in the **Player list title** field. In `config_gameplay.txt`, there are two keys for it directly below `server_name`:

```text
#default - uses server_name
player_list_title: default
player_list_title_rate: default
```

- **`player_list_title`**: The title shown at the top of the player list. With the value `default`, your `server_name` is used. If you enter your own text, the player list shows it instead of the server name.
- **`player_list_title_rate`**: The interval in seconds at which the player list title is refreshed. With `default`, the default value of 5 seconds applies.

An example of a custom title:

```text
player_list_title: Emerald Community – Player List
```

You change `player_list_title` in the **Player list title** field. There is no field of its own for `player_list_title_rate`: you find the key in the **Config Editor** in **Expert mode** under **More settings**, or you change it directly in the file via SFTP.

> [!NOTE]
> The `report_server_name` key further down in the file has nothing to do with the name in the server list – it is only used for player reports sent via a Discord webhook.

## Server name on verified servers

`server_name` must be set for verification. Once your server is verified, Northwood's [Community Server Guidelines](https://scpslgame.com/CSG.pdf) apply to it – this also covers the name that every player can see in the public server list. Check your new name against the guidelines before you change it. You can find more about verification in the [Get your server verified](/tutorials/gameserver/scp-secret-laboratory/get-server-verified) guide.

> [!TIP]
> Create a [backup](/tutorials/gameserver/create-backup) of your server before making larger changes to `config_gameplay.txt`.
