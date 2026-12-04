---
title: Redis
eleventyNavigation:
  key: Redis
  parent: Guides
  order: 1
---

[Redis](https://redis.io/) is a scalable key-value database management system.

> [!TIP] Tip
> This guide describes the installation on the [Public Cloud](/en/docs/admin-billing/billing/public-cloud-prices/).
> [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) users can request the installation of *Redis*
> [at the server level](/en/docs/web-hosting/databases/redis/).

In this example, you use [SSH access](/en/docs/web-hosting/remote-access/ssh/) with the following information:

- Account name: `[account]`
- Redis directory: `/home/[account]/redis/`
- Port: 8300 (you can use ports from 8300 to 8499)

> [!NOTE]
> Adjust these values to your needs.

## Installation

### Download and compile Redis

```sh
[account]@ssh:~/redis$ wget -O- https://github.com/redis/redis/archive/refs/tags/8.10.0.tar.gz | tar -xz --strip-components=1
[account]@ssh:~/redis$ make
```

### Start the service

Create the following [service](/en/docs/web-hosting/services/):

- *Command*: `./src/redis-server redis.conf --bind :: --port 8300 --protected-mode no`
- *Monitoring command*: `./src/redis-cli -h services-[account].alwaysdata.net -p 8300 ping`
- *Working directory*: `/home/[account]/redis`

For more options, run `/home/[account]/redis/src/redis-cli -h`.

Then configure the application. To connect to Redis, the application must use `services-[account].alwaysdata.net` and
port `8300`.

- [Install the PHP extension](/en/docs/web-hosting/databases/redis/php/)

## Authentication

By default, anyone can connect to Redis; there's no security. To restrict access, set up
[authentication](https://redis.io/docs/management/security/acl/).

Create the `users.acl` file, and then edit the `aclfile` line in the `redis.conf` Redis configuration file.

The following example sets a password (`[password]`) for the default user.

```sh
[account]@ssh:~/redis$ ./src/redis-cli -h services-[account].alwaysdata.net -p 8300
services-[account].alwaysdata.net:8300> ACL LIST
1) "user default on nopass sanitize-payload ~* &* +@all"

services-[account].alwaysdata.net:8300> ACL SETUSER default on >[password]

services-[account].alwaysdata.net:8300> ACL LIST
1) "user default on sanitize-payload #1ccc91f99d0c4c7a24e77941b18c0339ecb3eaf5ad7ae9ad816a7e69d83b69db ~* &* +@all"

services-[account].alwaysdata.net:8300> ACL SAVE
OK

services-[account].alwaysdata.net:8300> CONFIG REWRITE
OK

services-[account].alwaysdata.net:8300> AUTH default [password]
OK
```

- [`ACL LIST`](https://redis.io/commands/acl-list/) lists the users and gives information about their permissions.
- [`ACL SETUSER`](https://redis.io/commands/acl-setuser/) creates or edits users.
- [`ACL SAVE`](https://redis.io/commands/acl-save/) saves the users.
