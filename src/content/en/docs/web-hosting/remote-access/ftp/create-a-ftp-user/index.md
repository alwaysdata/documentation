---
title: Create an FTP user
eleventyNavigation:
  key: Create an FTP user
  parent: FTP
  order: 1
---

To connect to your account with _FTP_, you need a user. By default, a user with the name of your _account_ is created
with the account. You can create as many FTP users as you want, and manage them in the **Remote access > FTP** tab of
the administration interface.

![](images/admin-panel_list-ftp-users.png)

- Name: name of the FTP user, prefixed with the name of your account
- Password: password of the user
- Root directory: directory where the user lands after they log in

![](images/admin-panel_add-ftp-user.png)

> [!NOTE]
> FTP provides isolation: the user can't browse the parent directories of their root directory.
