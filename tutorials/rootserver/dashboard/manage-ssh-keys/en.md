---
slug: "manage-ssh-keys"
language: "en"
title: "How to Add SSH Keys for Your Root Servers"
description: "Store SSH keys in your account, share them with your team and add them automatically when you order a root server"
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
short_title: "Add SSH Keys"
sort: 4
related: ["rootserver/basic-configuration/secure-ssh-access", "rootserver/linux/connect-to-linux-server", "rootserver/dashboard/reinstall-operating-system", "general/teams/manage-roles-and-permissions"]
---

With an SSH key you log in to your Linux root server without a password. An SSH key consists of two parts: the private key, which stays on your computer, and the public key, which you store on the server. Under **SSH keys** in your account you save public keys once and select them whenever you order a root server.

> [!CAUTION]
> Only paste your public key into the dashboard, i.e. the contents of the file ending in `.pub`. Never share your private key.

## Create a key pair

If you do not have a key pair yet, create one on your computer, e.g. in PowerShell on Windows or in the terminal on Linux and macOS:

```bash
ssh-keygen -t ed25519
```

The public key is then stored in the file `id_ed25519.pub` in the `.ssh` folder of your user directory. Learn more in [Secure SSH access](/tutorials/rootserver/basic-configuration/secure-ssh-access).

## Add an SSH key

1. **Open the page**\
   Open **Account** from your user menu in the navigation bar. In the sidebar under **Resources**, click **SSH keys**.

2. **Open the dialog**\
   Click **Add key**. The **Add SSH key** dialog opens.

   !["SSH keys" page with one stored key "Laptop" and the "Add key" button highlighted](images/01-schluessel-hinzufuegen.en.webp)

3. **Paste the public key**\
   Copy the complete contents of your `.pub` file into the **Public key** field. It consists of a single line, e.g. `ssh-ed25519 AAAA... your-comment`.

4. **Give it a name**\
   Enter a name in the **Name** field that helps you recognize the key, e.g. the name of your laptop. The field is optional. If you leave it empty, the comment at the end of the key is used.

5. **Choose the visibility**\
   Under **Visibility**, choose between **Personal** (only you see the key) and **Team** (see below).

6. **Apply automatically**\
   Enable **Apply automatically** if the key should be selected automatically when you order a new root server.

   !["Add SSH key" dialog with the pasted public key (1), the name "Office laptop", the "Visibility" choice with "Personal" and "Team" (2) and "Apply automatically" (3)](images/02-ssh-schluessel-einfuegen.en.webp)

7. **Save**\
   Click **Add**. The key appears in the table with **Name**, **Fingerprint** and **Algorithm**. The fingerprint is a short checksum that identifies the key uniquely.

We notify you by email and in the bell in the dashboard about every key that is added or deleted. That way you notice immediately if someone else adds a key to your account or deletes one from it.

### Supported key types

| Type | Starts with |
| --- | --- |
| Ed25519 (recommended) | `ssh-ed25519` |
| RSA | `ssh-rsa` |
| ECDSA | `ecdsa-sha2-` |
| DSA (outdated) | `ssh-dss` |

If the message "This is not a valid SSH public key" or "The SSH key contains invalid characters" appears, copy the key again completely and without line breaks.

## Share keys with your team

An SSH key always belongs to you personally. With the visibility **Team** you make it visible to others: it becomes visible to the members of every team in which you are the owner or have the **Team SSH Keys** permission.

!["SSH keys" page with the own key "Laptop" whose "Team" switch is on (1) and the "Team keys" section with the key "Deploy Luca" and its owner luca (2)](images/03-schluessel-im-team-teilen.en.webp)

- To share an existing key, switch on the **Team** toggle in its row. Switching it off makes it personal again.
- Keys that others share with you appear in the **Team keys** section with their **Owner**. You can select them when ordering, but you cannot edit or delete them.
- Only its owner can edit or delete a key.

## How keys reach a server

1. **Select them when ordering**\
   When you order a root server while signed in, the order form contains the **SSH Keys** step. There you select up to 20 keys. Your own keys with **Apply automatically** are already selected. With **Create new SSH key** you add a new one right there. Learn how ordering works in [Order a server](/tutorials/general/billing/order-a-server).

2. **During setup**\
   On Linux systems, the selected keys are stored for the user `root` during setup. You then log in with your private key, see [Connect to your Linux server](/tutorials/rootserver/linux/connect-to-linux-server).

3. **During a reinstall**\
   If you reinstall the server, the keys selected when ordering are stored again. Keys of people who no longer belong to your team are no longer included.

> [!IMPORTANT]
> Keys are only assigned to a server when it is ordered. An existing server does not automatically receive a key you add to your account later. Add it there yourself to the file `~/.ssh/authorized_keys`, as described in [Secure SSH access](/tutorials/rootserver/basic-configuration/secure-ssh-access). On Windows servers, SSH keys are not stored automatically.

## Edit or delete a key

1. **Open the menu**\
   Click the menu on the right of your key's row.

2. **Edit**\
   Select **Edit** to change the **Name**, the **Visibility** or **Apply automatically** in the **Edit SSH key** dialog. Confirm with **Save**. You cannot change the key itself. For a different key, delete the old one and add the new one.

3. **Delete**\
   Select **Delete** and confirm with **Delete** in the **Delete SSH key** dialog. This cannot be undone. The key is also detached from all servers it was assigned to.

> [!WARNING]
> On a server that is already running, the deleted key may still be listed in the file `~/.ssh/authorized_keys`. Check it and remove the key there yourself if it should no longer have access, e.g. after a laptop was lost.

> [!TIP]
> If you can no longer log in after changing your SSH configuration, the [VNC console](/tutorials/rootserver/dashboard/use-vnc-console) still gets you onto your server. If something does not work, open a [support ticket](/tutorials/general/create-support-ticket) in the dashboard.
