---
slug: "set-java-arguments"
language: "en"
title: "How to Set Java Arguments for Your Minecraft Java Edition Server"
description: "Choose a Java flag preset and add your own Java and server arguments for a Minecraft Java Edition server in the Config Editor"
tags: []
date: "2026-12-04"
visibility: "public"
cta: "gameserver"
product_keys: ["minecraft"]
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Set Java Arguments"
sort: 33
related: ["gameserver/minecraft/improve-performance", "gameserver/minecraft/fix-server-crashes", "gameserver/minecraft/change-modpack", "gameserver/minecraft/install-mods"]
---

Your Minecraft server runs on Java. You set the arguments Java starts with in the **Config Editor**: you choose a ready-made **Java flag preset** and, if needed, add your own **Java arguments** and **server arguments**. You don't have to write the start command yourself.

> [!TIP]
> For most servers, choosing the right Java flag preset is enough. You only need your own arguments if a mod, a modpack or a plugin explicitly asks for them.

## Choose a Java flag preset

A Java flag preset is a ready-made set of Java flags that mainly tunes Java's garbage collection. This gives you fewer lag spikes.

| Preset | When to choose it |
| ------ | ----------------- |
| **None** | Java starts without an additional preset. This is the default. |
| **Aikar’s flags** | Your server runs Paper, Purpur or similar server software. |
| **Velocity flags** | Your server runs as a Velocity proxy. |

1. **Open the Config Editor**\
   Open your Minecraft server's dashboard and click **Config Editor** in the left sidebar.

2. **Choose the preset**\
   Click the **Network and performance** category on the left under **Settings**, or search for "Java flag preset". Choose the right preset under **Java flag preset**.

   ![Config Editor, search "Java flag preset", "Network and performance" card: the "Java flag preset" setting with the preset "Aikar’s flags" selected is highlighted](images/01-java-flag-paket.en.webp)

3. **Review and save**\
   Click **Review and save**. If your server is running, choose **Restart** under **When saving** in the **Save changes** dialog and confirm with **Stop, save and start**. If your server is stopped, the preset applies on the next start.

> [!NOTE]
> Don't add the flags of a preset again as your own Java arguments. Duplicate flags don't help, conflicting flags can keep the server from starting.

## Add your own Java and server arguments

You only find these two settings in **Expert mode**, in the **Server software** category:

| Setting | What it does |
| ------- | ------------ |
| **Additional Java arguments** | Passed to Java before `-jar` on start, e.g. `-Dfml.readTimeout=180`, so players don't run into a timeout when joining a large Forge modpack. |
| **Additional server arguments** | Passed to the server itself after `nogui` on start, e.g. `--forceUpgrade`, which makes Vanilla and Paper convert the world to the current Minecraft version on start. Because this happens on every start, remove such an argument again after the conversion. |

1. **Switch to expert mode**\
   Open the **Config Editor** and click **Expert mode** at the top. [Use the Config Editor](/tutorials/gameserver/use-config-editor) explains both modes.

2. **Enter the arguments**\
   Click the **Server software** category on the left under **Settings**. Enter your arguments under **Additional Java arguments** or **Additional server arguments**. Separate several arguments with spaces, without quotation marks. Each field holds up to 1024 characters.

   ![Config Editor in expert mode, "Server software" card: "Additional Java arguments" with the value -Dfml.readTimeout=180 (1) and "Additional server arguments" (2) are highlighted](images/02-zusaetzliche-parameter.en.webp)

3. **Review and save**\
   Click **Review and save** and choose **Restart** if your server is running. The arguments apply from the next start.

Every argument is passed exactly as you enter it. Characters such as `"`, `$` or `;` have no special meaning and reach Java as part of the argument. If you need a value with spaces, write the arguments into a text file in the server folder and enter `@` followed by the file name under **Additional Java arguments**, e.g. `@my-args.txt`. Java only understands such files from version 9 on.

To get rid of an argument, delete it from the field, save and restart the server.

## Argument files from modpacks

Some modpacks ship their Java arguments in a file of their own in the server folder. If one of these files is in the main folder of your server, your server uses it automatically on start, in this order:

1. `java9args.txt` (e.g. GT New Horizons)
2. `user_jvm_args.txt` (Forge servers)
3. `jvm_args.txt`

You don't have to set anything for this. Your **Additional Java arguments** are added after these files. You can edit the files in the **File Browser** or via [SFTP](/tutorials/gameserver/establish-sftp-connection). If a file should no longer be used, rename or delete it. Shortcuts (symbolic links) to such a file are not used.

## Troubleshooting

- **The server no longer starts after the change**\
  A misspelled or unknown argument keeps the server from starting. The console then shows e.g. `Unrecognized option`, `Unrecognized VM option` or `Error: Could not create the Java Virtual Machine.`. Remove the argument you added last, save and restart the server. If the error comes from an argument file, correct or remove the line there.

- **You cannot raise the memory this way**\
  The memory is always set by your plan. Your own `-Xmx` in the Java arguments or in an argument file is overridden by it. The percentage of it Java may use is set in **Expert mode** in the **Server software** category under **Memory for Java**. If you need more, increase the RAM via **Change Resources**, see [Change Resources](/tutorials/gameserver/change-resources).

- **An argument does not arrive the way you entered it**\
  Check whether you used quotation marks. They are not removed but passed as part of the argument. Enter the argument without quotation marks, or use an argument file for values with spaces.

- **The server runs but lags**\
  Check whether the chosen Java flag preset fits your server software. You find more settings in [Improve Performance](/tutorials/gameserver/minecraft/improve-performance).

> [!TIP]
> Create a [backup](/tutorials/gameserver/minecraft/create-backup) before larger changes, especially before you use server arguments such as `--forceUpgrade` that convert your world.
