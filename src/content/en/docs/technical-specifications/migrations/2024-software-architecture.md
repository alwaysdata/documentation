---
title: 2024 software architecture
eleventyNavigation:
  key: 2024 software architecture
  parent: Migrations
---

## Major changes

* SSL is now required for email protocols (IMAP, SMTP, and POP3) and remote access protocols (FTP and WebDAV).
* MongoDB and CouchDB databases are removed.
* MariaDB is upgraded to version 10.11.
* PostgreSQL is upgraded to version 16.

## SSL encryption required for email and remote access

You now need to enable SSL encryption to connect with the following protocols:

* email (IMAP, SMTP, and POP3)
* remote access (FTP and WebDAV)

This change doesn't affect your websites, which are still accessible without encryption. However, you can choose to
[force encryption](/en/docs/web-hosting/sites/ssl-tls/redirect-http-to-https/).

### Supported TLS versions

* TLS versions 1.2 and 1.3 are supported.
* TLS versions 1.0 and 1.1 are no longer supported.

This change doesn't affect your websites, for which you can still [configure TLS
yourself](/en/docs/web-hosting/sites/ssl-tls/configure-tls/).

## End of MongoDB support

**MongoDB** switched to an [SSPL license](https://www.mongodb.com/licensing/server-side-public-license/faq), which
legally prevents us from continuing to host MongoDB databases. So the migration deletes MongoDB databases, and you can
no longer create them.

You can do the following:

* Run MongoDB yourself [in a service](/en/docs/development/guides/mongodb). *alwaysdata then no longer manages
  MongoDB.* If you're on a Private Cloud, then we can help you with this operation.
* Migrate your databases to [MongoDB Atlas](https://www.mongodb.com/atlas).

## End of CouchDB support

We started to support **CouchDB** in 2011, but very few customers used it (less than 0.4% of our customers in 2024).
So we're ending CouchDB support: the migration deletes the databases, and you can no longer create them.

You can do the following:

* Run CouchDB yourself [in a service](/en/docs/development/guides/couchdb). *alwaysdata then no longer manages
  CouchDB.* If you're on a Private Cloud, then we can help you with this operation.
* Migrate your databases to a third-party provider, such as [Cloudant](https://www.ibm.com/products/cloudant).

## MariaDB upgrade

**MariaDB** is upgraded to [version 10.11](https://mariadb.com/kb/en/release-notes-mariadb-1011-series/).

You can read the release notes (your current version is shown in the *Databases > MySQL* section):

* from [10.6 to 10.11](https://mariadb.com/kb/en/upgrading-from-mariadb-10-6-to-mariadb-10-11/)
* from [10.5 to
  10.6](https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/upgrading/upgrading-from-to-specific-versions/upgrading-from-mariadb-10-5-to-mariadb-10-6)
* from [10.4 to 10.5](https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/upgrading/upgrading-from-to-specific-versions/upgrading-from-mariadb-10-4-to-mariadb-10-5)

## PostgreSQL upgrade

**PostgreSQL** is upgraded to [version 16](https://www.postgresql.org/docs/16/release-16.html). You can read the
[release notes](https://www.postgresql.org/docs/release/) (your current version is shown in the *Databases >
PostgreSQL* section).

**PostGIS** is upgraded to [version 3.4](https://postgis.net/docs/manual-3.4/) (previously 3.1).

## Language versions

### Switch to major versions

For [a few months](https://changelog.alwaysdata.com/409/detail/), you've been able to choose a major version of a
language rather than a specific minor version. This lets you automatically use the latest available minor version,
with the latest fixes.

The migration automatically replaces all selected versions with the matching major version. For example, PHP 8.3.1 is
replaced by PHP 8.3, which runs the latest available 8.3.x version. When we add a new PHP 8.3 version, it replaces the
previous version.

After the migration, you can still select a minor version. That specific version then runs, without automatic updates.

### Available versions

The following minor versions are available:

|Language|Available versions|
|---|---|
|PHP|`4.4.9` `5.2.17` `5.3.29` `5.4.45` `5.5.38` `5.6.40` `7.0.33` `7.1.33` `7.2.34` `7.3.33` `7.4.33` `8.0.30` `8.1.28` `8.2.19` `8.3.7`|
|Python|`2.4.6` `2.5.6` `2.6.9` `2.7.18` `3.3.7` `3.4.10` `3.5.10` `3.6.15` `3.7.17` `3.8.19` `3.9.19` `3.10.14` `3.11.9` `3.12.3`|
|Ruby|`1.8.7-p374` `1.9.3-p551` `2.0.0-p648` `2.1.10` `2.2.10` `2.3.8` `2.4.10` `2.5.9` `2.6.10` `2.7.8` `3.0.7` `3.1.6` `3.2.4` `3.3.2`|
|Node.js|`6.17.1` `8.17.0` `10.24.1` `12.22.12` `14.21.3` `16.20.2` `18.20.3` `20.14.0`|
|Elixir|`1.13.4` `1.14.5` `1.15.8` `1.16.3`|
|Java|`8.0.412` `11.0.23` `17.0.11` `21.0.3`|
|Deno|`1.43.5`|
|.NET|`6.0.31` `8.0.6`|

In particular, we removed the non-LTS versions of several languages:

* Node.js: 9, 11, 13, 15, 17, 19, and 21
* Java: 14
* .NET: 5

If you used one of these versions, then the next major version replaces it.

## Other updates

The operating system changes from *Debian 10 (Buster)* to *Debian 12 (Bookworm)*. So many software packages and
libraries are updated. Notable updates include the following:

* Erlang 25.2 (previously 21.2)
* GDAL 3.9 (previously 2.4)
* git 2.45 (previously 2.20)
* Go 1.22 (previously 1.17)
* MapServer 8.0 (previously 7.4)
* PROJ 9.4 (previously 5.2)
* QGIS 3.34 (previously 3.4)
* RabbitMQ 3.10 (previously 3.7)

### On Private Cloud

* **Redis**, if it's installed on your server, is upgraded to [version
  7.0](https://github.com/redis/redis/blob/7.0/00-RELEASENOTES) (previously 6.0).
* **MySQL**, if it's installed on your server, is upgraded to [version 8.0](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/).
* **Elasticsearch**, if it's installed on your server, is upgraded to version 8.17.

## Miscellaneous

* The `composer` command now runs **Composer** 2. To start Composer 1, use the `composer1` command.
* The default [HTTP log format](/en/docs/web-hosting/sites/customizing/formatting-http-logs/) becomes the **Advanced**
  format.
* **Transparent redirect** sites become **Reverse proxy** sites.
* The IP address 185.31.40.10 is an old, deprecated IP address, and we'll remove it.

## Tips and common issues

* You can make some changes yourself *before the migration*—for example, select the major versions of languages, use
  the *Advanced* log format, or change your *Transparent redirect* sites.

* On the [Public Cloud](/en/docs/admin-billing/billing/public-cloud-prices/), the migration moves your account to new
  servers, so the IP addresses of all services change. The **Advanced > Server status** menu lists the IP addresses
  that each server uses.
  * `[service]-[account].alwaysdata.net` addresses might not be immediately accessible from outside because of DNS
    propagation.
  * For domains that don't use our DNS servers, the previous HTTP server redirects traffic to the new HTTP server. This
    redirect might stop working, so we recommend that you change the IP addresses to point to the right server.

* To connect with SSH, you need to update your local `known_hosts` file. To do so, run the following command (*replace
  [account] with the account name*):

```sh
ssh-keygen -R ssh-[account].alwaysdata.net
```

### Errors after the migration

1. `cannot open shared object file: No such file or directory`

When some system libraries are updated, you need to recompile the code that uses them. The following libraries are
affected:

* `libtiff`

Applications usually don't use these libraries directly, but through dependencies (PHP extension, Python module, Ruby
gem, and others). To fix the issue, reinstall these dependencies on the new infrastructure.

## Why are migrations mandatory?

The main goal of architecture migrations is to update our servers to a more recent version of their operating system
(Debian). These updates are important for two reasons:

* Security. The authors or distributors of software don't support old versions forever. When software is no longer
  supported, it keeps working, but new security vulnerabilities are no longer fixed. If you keep using these old
  versions, then you put the security and reliability of your applications and data at risk.

* Access to recent software versions. The older an operating system is, the more likely it has difficulty running
  recent software. To keep offering you the latest versions of the software that we provide (or that you can install
  yourself in your account), we need a relatively recent version of the operating system.

We perform these infrastructure migrations every four years. This matches the lifetime of a Debian version (which is
[five years](https://wiki.debian.org/LTS), minus the time that we need for internal development before we switch to the
new versions). We think that this is a good balance: migrations aren't too frequent, and almost all recent software can
run.
