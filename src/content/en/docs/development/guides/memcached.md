---
title: Memcached
eleventyNavigation:
  key: Memcached
  parent: Guides
  order: 1
---

[Memcached](https://www.memcached.org/) is an object-oriented cache engine.

> [!TIP] Tip
> This guide explains how to install Memcached on the
> [Public Cloud](/en/docs/admin-billing/billing/public-cloud-prices/).
> For [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) users, *Memcached* can be [installed at the
> server level](/en/docs/web-hosting/databases/memcached/).

In this example, you use [SSH access](/en/docs/web-hosting/remote-access/ssh/) with the following information:

- Account name: `[account]`
- Memcached directory: `/home/[account]/memcached/`
- Port: 8300. You can use ports from 8300 to 8499.

> [!NOTE]
> Adjust these values to your needs.

## Step 1: Install Memcached

```sh
[account]@ssh:~/memcached$ wget -O- http://memcached.org/latest| tar -xz --strip-components=1
[account]@ssh:~/memcached$ ./configure && make
```

## Step 2: Start the service

Create the following [service](/en/docs/web-hosting/services/):

- *Command*: `./memcached -p 8300`
- *Working directory*: `/home/[account]/memcached`

For more options, run `/home/[account]/memcached/memcached -h`.

> [!CAUTION] Warning
> By default, anyone can connect to Memcached. There is no security. You can set up
> [authentication](https://github.com/memcached/memcached/wiki/SASLHowto).

Then configure the application. To connect to Memcached, the application must use `services-[account].alwaysdata.net`
and port `8300`.

- [Install the PHP extension](/en/docs/web-hosting/databases/memcached/php/)
