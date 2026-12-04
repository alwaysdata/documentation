---
title: Access your server with SSH keys
eleventyNavigation:
  key: Access your server with SSH keys
  parent: SSH
  order: 6
---

> [!NOTE]
> This feature is available only on [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) environments.

To manage the accounts of your server, you can install global SSH keys in the **SSH keys** tab of your server. These
keys let you log in to any account without its password.
![](images/admin-interface_global-ssh-keys.png)

Copy your public SSH key into this form. You can find it in a file of the `$HOME/.ssh` directory of your computer—for
example, `$HOME/.ssh/id_ed25519.pub`. If you don't have one, then you can
[generate it](/en/docs/web-hosting/remote-access/ssh/use-keys/).
