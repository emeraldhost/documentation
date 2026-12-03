---
slug: "mount-iso-and-rescue"
language: "en"
title: "How to Mount an ISO and Use a Rescue System on Your Root Server"
description: "Attach an ISO image to your root server, boot from it, use a rescue system or install your own operating system"
tags: []
date: "2026-12-01"
visibility: "public"
updated: "2026-12-01"
cta: "rootserver"
author: "EmeraldHost Team"
author_link: "https://emeraldhost.de"
author_img: "emeraldhost-team"
author_description: "The EmeraldHost team shares its knowledge so you get the most out of your server."
available_languages: ["de", "en"]
short_title: "Mount ISO and Rescue"
sort: 12
related: ["rootserver/dashboard/use-vnc-console", "rootserver/dashboard/reinstall-operating-system", "rootserver/dashboard/overview-and-power", "rootserver/dashboard/create-and-restore-backups"]
---

Under **ISO Images** you attach an ISO image to a virtual drive of your root server, as if you were inserting a CD or DVD. An ISO image is a file containing the contents of such a disc. With it you install your own operating system or boot a rescue system: an emergency system that runs directly from the ISO without starting your installed system, e.g. to rescue files or repair a broken configuration.

## Prerequisites

- Your team role needs the **ISO Images** permission.
- Your server has not expired and is not suspended.
- To operate the booted ISO you need the VNC console and therefore the **VNC Console** permission, see [Use the VNC console](/tutorials/rootserver/dashboard/use-vnc-console).

## The ISO Images page at a glance

Open your server's dashboard and click **ISO Images** in the left sidebar.

- **Mounted ISOs**\
  Your server has two virtual drives, **SATA0** and **SATA1**. For each one you see whether it is **Empty** or which ISO is mounted.
- **Available ISOs**\
  The table lists all ISO images with **ISO**, **Category** and status. Use **Search ISOs...** to find a specific ISO quickly.

The selection is fixed. You cannot upload your own ISO. You find e.g. installation media for Linux, BSD and Windows, rescue systems such as SystemRescue and Grml, and the VirtIO drivers for Windows.

## When a change takes effect

Important first: a running server only picks up a mounted or unmounted ISO once it is stopped and started again through the dashboard. Rebooting from inside the operating system is not enough. If the server is stopped while you mount, the change takes effect immediately.

As long as an ISO is mounted, your server boots from that ISO and not from its disk. That is why unmounting at the end is part of every use.

## Mount an ISO and boot from it

1. **Shut down the server**\
   Click **Shut Down** at the top right and confirm. Wait until the status shows **Offline**. The details are in [Overview, start and stop](/tutorials/rootserver/dashboard/overview-and-power).

2. **Choose an ISO**\
   Click **ISO Images** in the sidebar and look for the ISO you want under **Available ISOs**.

3. **Mount it**\
   Click **Mount** in its row. The ISO is placed on the first free drive automatically and you see the message "ISO mounted".

   !["Available ISOs" section with a search for SystemRescue (1) and the "Mount" button in the ISO row highlighted (2)](images/01-iso-einhaengen.en.webp)

4. **Start the server**\
   Click **Start** at the top right. Your server now boots from the ISO.

5. **Open the console**\
   Click the screen icon **Console** in the header. There you operate the booted ISO.

> [!NOTE]
> If you mount an ISO while the server is running, the message points this out: "The server only picks this up on its next stop and start; rebooting from inside the guest is not enough." Then stop and start the server through the dashboard. **Restart** in the **Actions** dropdown also stops and starts the server, so it counts too.

## Use a rescue system

A rescue system helps when your server no longer boots or you can no longer get in.

1. **Mount a rescue ISO**\
   Mount a rescue system as described above, e.g. SystemRescue or Grml. You find them in the **Category** `rescue`.

2. **Boot from the ISO**\
   Start the server and open the **Console**. The rescue system starts instead of your installed system.

3. **Repair**\
   In the rescue system you can mount your server's disk, save files or fix configuration files. The documentation of the respective rescue system explains the details.

4. **Back to the normal system**\
   Unmount the ISO (see below) and stop and start the server through the dashboard. It then boots from its disk again.

## Install your own operating system

1. **Mount the installation ISO**\
   With the server stopped, mount the installation medium.

2. **Add the drivers for Windows**\
   For a Windows installation, also mount an ISO with the VirtIO drivers, which you find in the **Category** `drivers`. Both drives are then in use. The server still boots from the Windows installer.

3. **Install**\
   Start the server, open the **Console** and follow the installer. You find your server's IP address and gateway under **Network** in the sidebar. If the installer needs a value you cannot find there, e.g. the netmask, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.

4. **Unmount the ISO**\
   After the installation, unmount all ISOs and stop and start the server through the dashboard. Otherwise it boots the installer again.

> [!CAUTION]
> Installing an operating system onto your server's disk overwrites the existing data. Create a backup first, see [Create and restore backups](/tutorials/rootserver/dashboard/create-and-restore-backups).

> [!IMPORTANT]
> A system you installed yourself initially lacks the helpers the dashboard uses to talk to your server, e.g. the QEMU Guest Agent. Then **Rotate Password** does not work, **Resource Usage** shows 0 for **Storage**, and the **Root Password** from the dashboard and your SSH keys are not applied automatically. To go back to a system prepared by us, use [Reinstall the operating system](/tutorials/rootserver/dashboard/reinstall-operating-system).

## Unmount an ISO

1. **Choose unmount**\
   Under **Mounted ISOs**, click **Unmount** for the drive in question.

   ![The two drives under "Mounted ISOs": SystemRescue 12.01 on SATA0 with the "Unmount" button highlighted, SATA1 is empty](images/02-iso-aushaengen.en.webp)

2. **Confirm**\
   Confirm with **Unmount** in the **Unmount ISO** dialog.

3. **Stop and start the server**\
   If the server was running, the message points out that a stop and start is needed. Stop and start it through the dashboard so it boots from its disk again.

## Error messages

| Message | Meaning |
| --- | --- |
| "No free drive" | Both drives are in use. Unmount an ISO first. |
| "ISO unavailable" | This ISO is no longer offered and cannot be mounted. |
| "Failed to mount ISO" | Mounting did not work, e.g. because the same ISO is already mounted. |
| "Server unavailable" | Another action is running. Try again once it has finished. |

> [!TIP]
> If you only want a fresh system from our selection, a reinstall without an ISO is faster, see [Reinstall the operating system](/tutorials/rootserver/dashboard/reinstall-operating-system). If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
