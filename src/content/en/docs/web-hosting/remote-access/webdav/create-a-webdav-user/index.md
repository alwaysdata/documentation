---
title: Create a WebDAV user
eleventyNavigation:
  key: Create a WebDAV user
  parent: WebDAV
  order: 1
---

To connect to your account with _WebDAV_, you need a user. By default, a user with the name of your `[account]` is
created with the account. You can create as many WebDAV users as you want, and manage them in the **Remote access >
WebDAV** tab of the administration interface.

![](images/admin-panel_list-webdav-users.png)

- Name: name of the WebDAV user, prefixed with the name of your account
- Password: password of the user
- Root directory: directory where the user lands after they log in

![](images/admin-panel_add-webdav-user.png)

> [!NOTE]
> WebDAV provides isolation: the user can't browse the parent directories of their root directory.
