---
title: Troubleshooting
eleventyNavigation:
  key: FTP troubleshooting
  parent: FTP
  order: 9
---

## Connection

After a number of failed login attempts on the server, an [IP block](/en/docs/technical-specifications/network/)
occurs.

> [!NOTE]
> alwaysdata keeps connection logs. In exceptional cases, you can request a copy.

### 530 Home Directory does not exist

Check that the root directory set in **Remote access > FTP** exists. If you aren't sure, set the root of the account:
`/`.

This error can have other causes, and it can occur sporadically. Try to connect again later, or contact
[support](https://admin.alwaysdata.com/support/add/).

### Response: 530 Login or password incorrect

The login and password don't match. Check them, or change your password in **Remote access > FTP**.

### ECONNREFUSED - Connection refused by server / ECONNRESET - Connection reset by peer

The connection is blocked before it reaches the alwaysdata servers. Try the following solutions:

- Check whether you use **active** or **passive** mode. In active mode, the FTP server chooses the port to use and
  initiates the connection. In passive mode, the FTP client initiates the connection. We recommend passive mode.
  - In **FileZilla**, go to _Edit > Settings > Connection > FTP_.
- Check that no software on your device acts as a firewall.
- Use another device.
- Use another internet connection.

If none of these solutions works, then try an [SFTP](/en/docs/web-hosting/remote-access/sftp/) connection.

> [!NOTE]
> The Wi-Fi networks of schools and hotels often block these services.

### ECONNABORTED - Connection aborted

The FTP connection starts from one IP address, but another IP address then connects in passive mode. Make sure that you
use only one IP address during the whole FTP connection.
If you can't fix this behavior, then you can try an [SFTP](/en/docs/web-hosting/remote-access/sftp/) connection.

## File access

### Some files aren't visible

By default, your FTP client doesn't necessarily show "hidden" directories and files, such as `.htaccess` files. This is
an **option of your FTP client**.

In **FileZilla**, go to _Server > Force showing hidden files_.
