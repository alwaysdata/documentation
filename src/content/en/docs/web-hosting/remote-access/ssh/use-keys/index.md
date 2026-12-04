---
title: Use SSH keys
eleventyNavigation:
  key: Use SSH keys
  parent: SSH
  order: 2
---

An SSH connection with your public key, with or without password login, has some advantages: stronger security, the
option of an "empty" password, and others. To set up your SSH account with a public key, follow these steps.

> [!NOTE]
> DSA keys [aren't accepted](https://www.openssh.com/legacy.html).

## Generate your private key

### On Windows

Use *PuTTY*, an SSH client that is
[available for free](https://www.chiark.greenend.org.uk/~sgtatham/putty/download.html).

- Start **PuTTYgen**, which PuTTY provides.
- Generate an **SSH-2 ED25519** key pair.
- Save the private key on your computer.

### On Unix or OS X

```sh
mkdir -p $HOME/.ssh
chmod 0700 $HOME/.ssh
ssh-keygen -t ed25519 -f $HOME/.ssh/id_ed25519
```

> [!TIP] Tip
> To never enter your password when you connect with SSH, enter an empty passphrase.

## Add the SSH key to the server

Go to the **Remote access > SSH/SFTP > SSH keys - 🔑** menu of the **SSH user** that you want.

![](images/ssh-users-list.png)

Then, click **Add an SSH key**.

![](images/add-ssh-key.png)

> [!TIP] Tip
> [Private Cloud](/en/docs/admin-billing/billing/choose-its-paas/) users can add
> [global keys to the server](/en/docs/web-hosting/remote-access/ssh/install-globally-ssh-keys/), which all accounts can
> use.
