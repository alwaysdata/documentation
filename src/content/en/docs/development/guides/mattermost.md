---
title: Mattermost
eleventyNavigation:
  key: Mattermost
  parent: Guides
  order: 1
---

[Mattermost](https://mattermost.com) is instant messaging software.

In this example, you use [SSH access](/en/docs/web-hosting/remote-access/ssh/) with the following information:

- Account name: `[account]`
- Mattermost directory: `/home/[account]/mattermost/`
- PostgreSQL database: `[account]_mattermost`. Create it in the **Databases > PostgreSQL** menu of the administration
  panel.
- Port: 8300. You can use ports from 8300 to 8499.

> [!NOTE]
> Replace `[version]` with the correct information. Adjust these values to your needs.

## Installation

```sh
[account]@ssh:~/mattermost$ wget -O- https://releases.mattermost.com/[version]/mattermost-[version]-linux-amd64.tar.gz | tar -xz --strip-components=1
[account]@ssh:~/mattermost$ mkdir data
```

[Download page](https://mattermost.com/deploy/)

## Configuration

Create a database and its user in the **Databases** menu. In this example, both are named `[account]_mattermost`.

Edit the `/home/[account]/mattermost/config/config.json` file to set the following:

```txt
"ListenAddress": ":8300",
"LocalModeSocketLocation": "/home/[account]/admin/tmp/mattermost_local.socket",
```

- PostgreSQL

```txt
"DriverName": "postgres",
"DataSource": "postgres://[account]_mattermost:[pgsql_password]@postgresql-[account].alwaysdata.net:5432/[account]_mattermost?sslmode=disable&connect_timeout=10",
```

## Start the service

Create a [service](/en/docs/web-hosting/services/) with the following details:

- *Command*: `/home/[account]/mattermost/bin/mattermost`
- *Working directory*: `/home/[account]/mattermost`

## Create the site

Create a [site](/en/docs/web-hosting/sites/add-a-site/) of the **Reverse proxy** type with the following details:

- *Remote URL*: `http://services-[account].alwaysdata.net:8300`
