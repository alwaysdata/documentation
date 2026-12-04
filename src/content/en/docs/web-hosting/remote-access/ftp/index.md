---
title: FTP
eleventyNavigation:
  key: FTP
  parent: Remote access
  order: 1
---

FTP, for [File Transfer Protocol](https://en.wikipedia.org/wiki/File_Transfer_Protocol), is a protocol that shares
files over a remote network.

- [API - FTP](https://api.alwaysdata.com/v1/ftp/doc/)
- [Create an FTP user](/en/docs/web-hosting/remote-access/ftp/create-a-ftp-user/)
- [Upload files with FileZilla](/en/docs/web-hosting/remote-access/ftp/use-filezilla/)
- [Troubleshooting](/en/docs/web-hosting/remote-access/ftp/troubleshooting/)

## Connect with FTP

|Information||
|---|---|
|Host|**ftp-[account].alwaysdata.net**|
|Port|**990 (SSL/TLS)**|
|Alternative port|21 (STARTTLS)|
|Login|**user** (**[account]**) and the associated **password**|

You can configure these users in the **Remote access > FTP** tab of the administration interface.
![](admin-panel_list-ftp-users.png)

Each user can have up to _10_ simultaneous connections. On Private Cloud environments, you can request a different
limit.

## .ftpaccess

To change the FTP configuration of a folder, create an [.ftpaccess](http://www.proftpd.org/docs/howto/ftpaccess.html)
file in it.

### Example: Give a user read-only access

At the root of the folder, create an `.ftpaccess` file with the following directive:

```txt
<Limit WRITE>
DenyUser [FTP user]
</Limit>
```

## Miscellaneous

Passive mode uses the _53000-53999_ port range.

---

- [FileZilla](https://filezilla-project.org/download.php): free FTP client
