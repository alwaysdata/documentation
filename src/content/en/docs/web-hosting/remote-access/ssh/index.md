---
title: SSH
eleventyNavigation:
  key: SSH
  parent: Remote access
  order: 3
---

SSH, for [Secure Shell](https://en.wikipedia.org/wiki/Secure_Shell), is a connection protocol secured by an exchange of
encryption keys at the start of the connection. alwaysdata provides it on ALL of its environments.

- [API - SSH](https://api.alwaysdata.com/v1/ssh/doc/)
- [Create an SSH user](/en/docs/web-hosting/remote-access/ssh/create-a-ssh-user/)
- [Troubleshooting](/en/docs/web-hosting/remote-access/ssh/troubleshooting/)

<!-- -->

- [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) users:
  - [SSH two-factor authentication](/en/docs/web-hosting/remote-access/ssh/ssh-two-factor-authentication/)
  - [Global SSH keys](/en/docs/web-hosting/remote-access/ssh/install-globally-ssh-keys/)

> [!NOTE]
> All of our plans are managed, so `root` access isn't available.

## Connect with SSH

|Information||
|---|---|
|Host|ssh-[account].alwaysdata.net|
|Ports|22|
|Login|user and the associated password OR SSH keys|

You can configure these users, including their [shell](https://en.wikipedia.org/wiki/Unix_shell), in the **Remote
access > SSH/SFTP** tab of the administration interface. This tab also shows the _fingerprints_ of the SSH server of
the account.
![](admin-panel_ssh-users-list.png)

### From a terminal

Open your terminal, and then enter the following command:

```ssh
ssh [account]@ssh-[account].alwaysdata.net
```

### From the web

If you're behind a firewall, our [web interface](https://tsl0922.github.io/ttyd/) lets you use the SSH protocol from
your browser. To use it, enter `https://ssh-[account].alwaysdata.net` in the address bar of your web browser.

This solution is slow and unreliable. It doesn't replace an SSH client.

> [!NOTE]
> This interface isn't compatible with the [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/).

## Miscellaneous

The **Remote access > SSH/SFTP** tab of the administration interface shows the _fingerprints_ of our SSH servers.

To see the running processes, go to the **Advanced > Processes > SSH** menu.

SSH users aren't in a `chroot`. Even if the root directory of the user isn't the root of the account, the user can
access the whole account. To use `chroot`, use [SFTP](/en/docs/web-hosting/remote-access/sftp/) or
[FTP](/en/docs/web-hosting/remote-access/ftp/).

---

- [OpenSSH](https://www.openssh.com/)
- [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/download.html): SSH terminal for Windows
