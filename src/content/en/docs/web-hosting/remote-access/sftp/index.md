---
title: SFTP
eleventyNavigation:
  key: SFTP
  parent: Remote access
  order: 2
---

The SFTP protocol, for [SSH File Transfer Protocol](https://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol), secures
an FTP transfer through an SSH tunnel. Users can then use a graphical interface with the FTP client of their choice.

## Connect with SFTP

In **Remote access > SSH/SFTP**, enable *password login* for your SSH user.

![](images/admin-panel_ssh-users-list.png)

Then, enter the SSH login details in your FTP client. For example, with the `[account]` account and the
[FileZilla](https://filezilla-project.org/) FTP client:

* user: `[account]`
* password
* hostname: `ssh-[account].alwaysdata.net`
* port: `22`

![](images/filezilla_sftp-connection.png)

## Miscellaneous

Users with the **SFTP only** shell are in a `chroot`. This shell can't access the `/home/[account]/admin/mail` and
`/home/[account]/admin/backup` directories.

Don't confuse SFTP with the [FTPS](/en/docs/web-hosting/remote-access/ftp/) protocol, which is an FTP transfer secured
by the SSL or TLS protocols.
