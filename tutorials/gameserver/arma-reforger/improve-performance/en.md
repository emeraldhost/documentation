---
slug: "improve-performance"
language: "en"
title: "How to Improve Performance on Your Arma Reforger Server"
description: "Improve performance on an Arma Reforger server – server FPS, view distances, AI and navmesh"
tags: []
date: "2026-10-02"
visibility: "public"
cta: "gameserver"
product_keys: ["arma-reforger"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Improve Performance"
sort: 12
related: ["gameserver/arma-reforger/disable-ai", "gameserver/arma-reforger/configure-server", "gameserver/arma-reforger/read-server-log", "gameserver/arma-reforger/troubleshoot-server"]
---
The performance of your Arma Reforger server depends mainly on the server FPS, the view distances, the number of AI units and the installed mods. In this guide, we'll show you which settings you can adjust for this in the dashboard and in `config.json`.

> [!NOTE]
> Some values in `config.json` are overwritten from the **Config Editor** of the dashboard on every server start. The entries under `gameProperties` and `operating` described here are not among them and are kept. You can find an overview of all entries under [Configure Server](/tutorials/gameserver/arma-reforger/configure-server).

## Limit server FPS

The server FPS value determines how many times per second your server simulates the game world. Bohemia Interactive strongly recommends limiting the server FPS to a value between 60 and 120 – without a limit, the server can try to use all available resources.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter maximum server FPS**\
   Switch to **Expert mode** and enter a value between `60` and `120` in the **Maximum server FPS** field in the **Operation and performance** section. The default is `120`.

4. **Restart the server**\
   Save the setting and restart your server.

> [!WARNING]
> Do not leave the **Maximum server FPS** field empty. An empty field means no limit – the server can then try to use all available resources.

## Measure performance

With the **Log FPS every** field, your server regularly writes a line with performance values to the console and to the server log. This lets you check whether your changes have an effect.

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Enter interval**\
   Switch to **Expert mode** and, in the **Log FPS every** field in the **Operation and performance** section, enter after how many seconds a new line should be written, e.g. `60` for once per minute. With `0`, the output is disabled.

4. **Restart the server**\
   Save the setting and restart your server.

> [!TIP]
> **Example**
>
> ```text
> FPS: 60.0, frame time (avg: 16.7 ms, min: 9.3 ms, max: 23.7 ms), Mem: 3291106 kB, Player: 2, AI: 104, Veh: 0 (17), Proj (S: 12, M: 0, G: 0 | 12), RplItemsS: 410, RplItemsC0: 17068
> ```

### Values of the performance statistics

| Value | Meaning |
| ----- | ------- |
| `FPS` | Current server FPS |
| `frame time` | Average (`avg`), minimum (`min`) and maximum (`max`) time the server needs for one frame |
| `Mem` | Current memory usage in kilobytes as reported internally by the server |
| `Player` | Number of players on the server |
| `AI` | Number of AI units currently spawned on the server |
| `Veh` | The number in parentheses is the number of vehicles currently spawned on the server |

> [!NOTE]
> The `Mem` value is only an approximation by the server and may differ from the actual memory usage.

> [!TIP]
> You can find out how to find older output in the server log under [Read Server Log](/tutorials/gameserver/arma-reforger/read-server-log).

## Adjust view distances in config.json

You set the view distances of your server in the **Config Editor** in the **Gameplay and view** area. The fields write the matching entries under `gameProperties` in `config.json`. Lower values for **Maximum view distance** and **Network view distance** can reduce the load on your server, as fewer objects are transferred to the players. Keep in mind that objects outside the **Network view distance** are not transferred to the players.

| Field in the Config Editor | Entry in the config.json | Range | After the installation | Description |
| -------------------------- | ------------------------ | ----- | ---------------------- | ----------- |
| **Maximum view distance** | `serverMaxViewDistance` | 500 – 10000 | `500` | Maximum view distance on the server in meters |
| **Network view distance** (Expert mode) | `networkViewDistance` | 500 – 5000 | `1000` | Maximum range in meters in which objects are transferred to the players over the network |
| **Minimum grass distance** (Expert mode) | `serverMinGrassDistance` | 0 or 50 – 150 | `50` | Minimum grass distance in meters that is forced on the players. With `0`, no distance is forced. |

1. **Open dashboard**\
   Open the dashboard of your server.

2. **Open the Config Editor**\
   Navigate to the **Config Editor**.

3. **Adjust values**\
   Enter the desired values in the **Gameplay and view** area. You only see the **Network view distance** and **Minimum grass distance** fields once you switch to **Expert mode**.

4. **Restart the server**\
   Save the setting and restart your server.

## Limit the number of AI units

Many AI units significantly increase the load on your server. With the **AI limit** field in the **Config Editor** in the **Operation and performance** area, you set an upper limit. Once it is reached, no further AI units can be spawned. After the installation, the field is set to `-1`, so no limit is set.

> [!TIP]
> You can find out how to set the **AI limit** or disable the AI completely under [Disable or Limit AI](/tutorials/gameserver/arma-reforger/disable-ai).

## Disable navmesh streaming (optional)

The AI uses a so-called navmesh to move across the map. When navmesh streaming is active, the server loads this navmesh piece by piece. When it is disabled, the server loads the entire navmesh into memory. This provides slightly better server performance and faster reactions of moving AI units, but needs more memory.

This is controlled by the `disableNavmeshStreaming` entry in the `"operating"` section of `config.json`. There is no field for it in the **Config Editor**. After the installation, the file contains `"disableNavmeshStreaming": []`, so navmesh streaming is already disabled for all navmeshes on your server.

| Value | Effect |
| ----- | ------ |
| Entry not present | Navmesh streaming is active |
| `[]` | Navmesh streaming is disabled for all navmeshes (after the installation) |
| `["Soldiers", "BTRlike"]` | Navmesh streaming is only disabled for the listed navmeshes |

> [!WARNING]
> Depending on the map, your server needs up to several hundred MB more memory without navmesh streaming. Check whether your server has enough memory, e.g. with the `Mem` value of the [performance statistics](#values-of-the-performance-statistics).

This is how you change the entry, e.g. if memory runs short:

1. **Stop the server**\
   Stop your server via the dashboard.

2. **Connect via SFTP**\
   Connect to your server via [SFTP](/tutorials/gameserver/establish-sftp-connection).

3. **Open config.json**\
   Open the file `config.json` in the root directory and find the `"operating"` section.

4. **Adjust the entry**\
   To enable navmesh streaming again, remove the line `"disableNavmeshStreaming": []`. If the entry is not the last one in the `"operating"` section, remove the comma at the end of the line with it. If it is the last entry, remove the comma at the end of the entry before it instead. To disable streaming only for certain navmeshes, enter their names in the brackets:

   ```json
   "operating": {
     ...
     "disableNavmeshStreaming": ["Soldiers", "BTRlike"],
     ...
   }
   ```

   `...` stands for the remaining unchanged entries in the `"operating"` section.

   > [!TIP]
   > Check the file with a JSON formatter like [JSONLint](https://jsonlint.com/) after editing – a single missing or extra comma is enough to prevent the server from starting.

5. **Start the server**\
   Save the file and start your server.

> [!NOTE]
> If the entry is missing in your `config.json` and you want to disable navmesh streaming, add the line `"disableNavmeshStreaming": []` to the `"operating"` section. If there is no `"operating"` section yet, create it at the top level after the `"game"` section and put a comma after the closing bracket of `"game"`.

## Reduce mods

Every mod increases the load on your server. Mods that add many objects, vehicles or AI units in particular affect performance. Therefore, only use the mods you really need and remove entries you no longer need from the `"mods"` section – stop your server beforehand. You can find out how to manage mods under [Add Mods](/tutorials/gameserver/arma-reforger/add-mods).
