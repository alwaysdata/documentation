---
title: Create an SSH user
eleventyNavigation:
  key: Create an SSH user
  parent: SSH
  order: 1
---

To connect to your account with _SSH_, you need a user. By default, a user with the name of your _account_ is created
with the account. You can manage your SSH users in the **Remote access > SSH** tab of the administration interface.

![](images/admin-panel_ssh-users-list.png)

- Name: name of the SSH user, prefixed with the name of your account
- Password: password of the user. You need it for the first SSH connection. You can then use
  [key-based login](/en/docs/web-hosting/remote-access/ssh/use-keys/).
- "HOME" directory: directory where the user lands after they log in
- [Shell](https://en.wikipedia.org/wiki/Unix_shell): command interpreter of your user

![](images/admin-panel_ssh-users-add.png)

> [!NOTE]
> Unlike FTP, SSH provides no isolation. The user can browse all of the directories of the account.

<!-- -->

> [!NOTE]
> You can create as many SSH users as you want. However, we don't recommend it, because of permission problems on
> folders and files.
