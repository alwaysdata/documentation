---
title: WebDAV
eleventyNavigation:
  key: WebDAV
  parent: Remote access
  order: 4
---

WebDAV, for [Web-based Distributed Authoring and Versioning](http://www.webdav.org/), lets users edit and manage files
on remote web servers collaboratively.

- [API - WebDAV](https://api.alwaysdata.com/v1/webdav/doc/)
- [Create a WebDAV user](/en/docs/web-hosting/remote-access/webdav/create-a-webdav-user/)

## Connect with WebDAV

|Information||
|---|---|
|Host|webdav-[account].alwaysdata.net|
|Ports|80 (HTTP) or 443 (HTTPS)|
|Login|**user** (**[account]**) and the associated **password**|

You can configure these users in the **Remote access > WebDAV** tab of the administration interface.
![](admin-panel_list-webdav-users.png)

### On Windows

1. Right-click the **My Computer** or **Computer** icon.
2. Select **Map network drive**. In the _Folder_ field, enter the following URL:
    - on Vista and later: `https://webdav-[account].alwaysdata.net/`
3. Select _Connect using different credentials_, and then enter the credentials of the WebDAV user. Confirm, and then
   click _Finish_.

### On macOS

1. In the **Finder**, select _Go > Connect to Server_.
2. In the _Server Address_ field, enter `https://webdav-[account].alwaysdata.net/`.
3. Click _Connect_, and then click _Connect_ in the second dialog to continue. As "Registered User", enter the name and
   password of the WebDAV user, and then click _Connect_.

### With rclone (Linux or macOS)

[**rclone**](https://rclone.org/) is a tool that syncs and manages files on cloud storage services and network shares,
including WebDAV.

#### Install rclone

Download and install rclone:

```sh
curl https://rclone.org/install.sh | sudo bash
```

Or use your package manager:

```sh
# Debian/Ubuntu
$ sudo apt install rclone

# Fedora/RHEL
$ sudo dnf install rclone

# macOS
$ brew install rclone
```

#### Configure rclone

Create an interactive rclone configuration:

```sh
rclone config
```

Select the option to create a new remote, and then select the **webdav** type. Then, follow these steps:

1. Name your remote—for example, `alwaysdata`.
2. Enter the URL of your WebDAV server: `https://webdav-[account].alwaysdata.net/`.
3. Enter your WebDAV login, in the `[account](_…)` format.
4. Enter your WebDAV password.
5. Confirm the settings, and then save the configuration.

#### Use rclone

After you configure rclone, you can do the following actions:

**List files:**

```sh
rclone ls alwaysdata:
```

**Mount as a file system:**

```sh
mkdir -p ~/alwaysdata
rclone mount [--daemon] --vfs-cache-mode writes alwaysdata: ~/alwaysdata
```

The `--daemon` option runs the process as a daemon and returns control to the terminal.
If you get the
`Fatal error: failed to mount FUSE fs: fusermount: exec: "fusermount": executable file not found in $PATH` error, then
install the `fuse3` package.

**Sync files:**

```sh
# Download from alwaysdata
$ rclone sync alwaysdata:/ ~/Documents/backup/

# Upload to alwaysdata
$ rclone sync ~/Documents/ alwaysdata:/
```

> [!NOTE]
> Replace `webdav-[account].alwaysdata.net` with your WebDAV hostname, which is available in **Remote access >
> WebDAV**.
