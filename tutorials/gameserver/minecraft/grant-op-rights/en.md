---
slug: "grant-op-rights"
language: "en"
title: "How to Grant OP Rights on a Minecraft Java Edition Server"
description: "Grant OP rights on a Minecraft Java Edition server"
tags: []
date: "2023-10-15"
visibility: "public"
updated: "2026-12-01"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Grant OP Rights"
sort: 15
related: ["gameserver/minecraft/manage-players", "gameserver/minecraft/enable-whitelist", "gameserver/minecraft/kick-ban-players", "gameserver/minecraft/fix-server-crashes"]
---

OP rights let players use commands on your Minecraft Java Edition server. The easiest way to assign them is the **Players** page of your server's dashboard, alternatively by command or via the `ops.json` file.

## Assign OP rights in the dashboard (recommended)

For this way you don't need OP rights in the game yourself.

1. **Open the players page**\
   Open your server's dashboard and click **Players** in the left sidebar.

2. **Make the player an operator**\
   Click **Add player**, enter the **Minecraft name**, choose **Operator** under **Where to?** and click **Make op**.\
   If your server is stopped, we add the player to the `ops.json` file with level 4. If your server is running, the entry goes to the console as the command `op` and the player gets the level set under `op-permission-level` in the `server.properties` file.

   !["Add player" dialog with the Minecraft name Emma (1), the "Operator" option picked under "Where to?" (2) and the "Make op" button (3)](images/01-op-geben.en.webp)

3. **Adjust the level (optional)**\
   Open the player's detail page and choose a level from 1 to 4 under **Operator level** in the **Permissions and access** box. In the **…** menu of the player list you can also use **Change op level** or **Remove op**.

   ![Player list with the menu of Jonas open, the "Change op level" entry is highlighted](images/02-op-level-aendern.en.webp)

> [!IMPORTANT]
> The operator level is stored in the `ops.json` file and can only be changed while the server is stopped. If the server is running, Minecraft overwrites the change again.

> [!TIP]
> You set the level new operators get in the **Config Editor** in **Expert mode** under **Level of new OPs**. This is the `op-permission-level` entry in the `server.properties` file, the default is `4`.

![Config editor in expert mode, search "Level of new OPs", "Players and access" card: the "Level of new OPs" setting with level 4 is highlighted](images/03-stufe-neue-ops.en.webp)

You can find all features of the page under [Manage players](/tutorials/gameserver/minecraft/manage-players). Alternatively, you can still assign OP rights by command or via the `ops.json` file.

## Assign OP rights via the in-game chat

> [!WARNING]
> To execute this command, you must already have OP rights. If you do not have these, use the [console](#console) or the [ops.json](#ops-json) method instead.

> [!NOTE]
> When assigning OP rights, players automatically receive the OP level that is defined in the `server.properties` file under the `op-permission-level` entry.

1. **Log in**\
   Log in to your Minecraft server.

2. **Open the chat**\
   Open the chat. By default with the `t` key.

3. **Enter the command**\
   Enter the following command to make the player an operator:

   ```text
   /op <playername>
   ```

<a name="console"></a>

## Assign OP rights via the server console

> [!WARNING]
> All commands must be entered in the console without `/`!

> [!NOTE]
> When assigning OP rights, players automatically receive the OP level that is defined in the `server.properties` file under the `op-permission-level` entry.

1. **Open the dashboard**\
   Open your server's dashboard.

2. **Open the console**\
   Click **Console** in the left sidebar. Alternatively, use the **Live Console** box in the **Overview**.

3. **Enter the command**\
   Enter the following command to make the player an operator:

   ```text
   op <playername>
   ```

   !["Live Console" card with the start lines of the server, the input with the command op Jonas is highlighted](images/04-konsole-op.en.webp)

<a name="ops-json"></a>

## Assign OP rights via the ops.json file

1. **Stop the server**\
   Stop your server before you edit the file. If it is running, Minecraft overwrites the change again.

2. **Open ops.json**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection) and open the file `ops.json`.

3. **Add the entry**\
   Insert the following entry within the square brackets `[]`:

   ```text
   {
       "uuid": "<playeruuid>",
       "name": "<playername>",
       "level": 4,
       "bypassesPlayerLimit": false
   }
   ```

4. **Start the server**\
   Save the file and start your server.

> [!NOTE]
> If you want to enter several players, separate the entries with a comma `,`:
>
> ```text
> {
>     "uuid": "<player1uuid>",
>     "name": "<player1name>",
>     "level": 4,
>     "bypassesPlayerLimit": false
> },
> {
>     "uuid": "<player2uuid>",
>     "name": "<player2name>",
>     "level": 4,
>     "bypassesPlayerLimit": false
> }
> ```

<a name="op-level"></a>

### OP levels

| Level | Description |
|-------|-------------|
| 1 | Can change protected spawn areas |
| 2 | Can edit command blocks and use basic commands (except level 3-4 commands) |
| 3 | May execute sanctions such as `/kick`, `/ban` etc. |
| 4 | Has full administrative control, including server commands such as `/stop` |

> [!NOTE]
> `bypassesPlayerLimit` allows the player to join the server even if the player limit has been reached.

> [!TIP]
> You can look up a player's UUID by their name, e.g. at **NameMC**.
