---
title: MongoDB
eleventyNavigation:
  key: MongoDB
  parent: Guides
  order: 1
---

[MongoDB](https://www.mongodb.com/) is a document-oriented NoSQL database management system.

In this example, you use [SSH access](/en/docs/web-hosting/remote-access/ssh/) with the following information:

- Account name: `[account]`
- MongoDB directory: `/home/[account]/mongodb/`

> [!NOTE]
> Adjust these values to your needs.

## Installation

### Download MongoDB

```sh
[account]@ssh:~$ mkdir mongodb
[account]@ssh:~$ cd mongodb
[account]@ssh:~/mongodb$ wget -O- https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-debian12-8.0.1.tgz | tar -xz --strip-components=1
[account]@ssh:~/mongodb$ mkdir -p data log
```

Choose the *tgz* package and the *Debian* platform of the
[latest tarball version](https://www.mongodb.com/try/download/community).

### Start the service

Create a [service](/en/docs/web-hosting/services/) with the following details:

- *Command*: `./bin/mongod --dbpath ./data/ --logpath ./log/mongo.log --ipv6 --bind_ip_all --port=27017`
- *Working directory*: `/home/[account]/mongodb`

[Public Cloud](/en/docs/admin-billing/billing/public-cloud-prices/) users must set the service to use a port from 8300
to 8499 instead of the default MongoDB port.

The address to connect to the MongoDB instance is `services-[account].alwaysdata.net:[port]`.

> [!NOTE]
> Replace `[port]` with the port that you chose in the command.

### Create the firewall rule

To access the port from outside, [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) users must open
it with a [firewall](/en/docs/technical-specifications/configure-firewall/) rule:

| Label | Value |
| --- | --- |
| Protocol | UDP/TCP |
| Type | ACCEPT |
| Direction | Inbound |
| Hosts | \<leave empty> |
| Ports | 27017 |
| IP version | IPv4/IPv6 |

## Download and install the utilities

- [mongosh](https://www.mongodb.com/try/download/shell): choose the *tgz* package and the *Linux x64* platform of the
  latest version.

```sh
[account]@ssh:~/mongodb$ wget -O- https://downloads.mongodb.com/compass/mongosh-2.3.2-linux-x64.tgz | tar -xz --strip-components=0
[account]@ssh:~/mongodb$ mv mongosh-2.3.2-linux-x64/bin/* bin/
[account]@ssh:~/mongodb$ rm -rf mongosh-2.3.2-linux-x64
```

- [cli](https://www.mongodb.com/try/download/database-tools): choose the *tgz* package and the *Debian 12.0 x86-64*
  platform of the latest version.

```sh
[account]@ssh:~/mongodb$ wget -O- https://fastdl.mongodb.org/tools/db/mongodb-database-tools-debian12-x86_64-100.10.0.tgz | tar -xz --strip-components=0
[account]@ssh:~/mongodb$ mv mongodb-database-tools-debian12-x86_64-100.10.0/bin/* bin/
[account]@ssh:~/mongodb$ rm -rf mongodb-database-tools-debian12-x86_64-100.10.0
```

All of the executables are then in `/home/[account]/mongodb/bin`.

## Authentication

In this step, you create the *admin* user, as described in the
[MongoDB documentation](https://www.mongodb.com/docs/manual/tutorial/configure-scram-client-authentication/#create-the-user-administrator).

```sh
[account]@ssh: ~/mongodb$ ./bin/mongosh services-[account].alwaysdata.net:[port]
Current Mongosh Log ID: 6707c8c098d8f59e6efe6910
Connecting to:          mongodb://services-[account].alwaysdata.net:[port]/?directConnection=true&appName=mongosh+2.3.2
Using MongoDB:          8.0.1
Using Mongosh:          2.3.2

------

test> use admin
switched to db admin
admin> db.createUser(
...   {
...     user: "admin",
...     pwd: "mysuperpassword",
...     roles: [
...       { role: "userAdminAnyDatabase", db: "admin" },
...       { role: "readWriteAnyDatabase", db: "admin" }
...     ]
...   }
... )
{ ok: 1 }
admin>
```

> [!NOTE]
> Replace `mysuperpassword` with the password of your choice.

You can then add the `--auth` option to the command of the [service](#start-the-service).
