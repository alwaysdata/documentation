---
title: 2020 software architecture
eleventyNavigation:
  key: 2020 software architecture
  parent: Migrations
---

This migration is mainly a general update of the software available on our servers. It moves the account to new
servers that run the 2020 architecture. **All** servers (HTTP, SSH, databases, and others) can change.

## Why are migrations mandatory?

The main goal of architecture migrations is to update our servers to a more recent version of their operating system
(Debian). These updates are important for two reasons:

- Security. The authors or distributors of software don't support old versions forever. When software is no longer
  supported, it keeps working, but new security vulnerabilities are no longer fixed. If you keep using these old
  versions, then you put the security and reliability of your applications and data at serious risk.

- Access to recent software versions. The older an operating system is, the more likely it has difficulty running
  recent software. To keep offering you the latest versions of the software that we provide (or that you can install
  yourself in your account), we need a relatively recent version of the operating system.

We perform these infrastructure migrations about every four years. This matches the lifetime of a Debian version
(which is [five years](https://wiki.debian.org/LTS), minus the time that we need for internal development before we
switch to the new versions). We think that this is a good balance: migrations aren't too frequent, and almost all
recent software can run.

---

This document describes the major incompatibilities that this migration introduces. We try to be as complete as
possible, but we can't list every change.

## Apache

Apache _2.2_ is no longer available. Accounts that used this version automatically switch to [Apache
_2.4_](https://httpd.apache.org/docs/2.4/).

Global directives that users add, either in **Web > Configuration** or in the configuration of a **Custom Apache**
site, are now inserted **after** the default directives. So users can now override these default directives.

## Databases

### MySQL

MariaDB is upgraded to [version 10.4](https://mariadb.com/kb/en/release-notes-mariadb-104-series/).

### PostgreSQL

PostgreSQL is upgraded to [version 12](https://www.postgresql.org/docs/12/release-12.html).

### MongoDB

MongoDB is upgraded to [version 4.2](https://www.mongodb.com/docs/v5.3/release-notes/4.2/).

### CouchDB

CouchDB is upgraded to [version 3.0](https://docs.couchdb.org/en/stable/whatsnew/3.0.html#version-3-0-0).

## Languages

To find the current version of your account, log in with [SSH](/en/docs/web-hosting/remote-access/ssh/) and run the
`cat /etc/debian_version` command.

### PHP

|Versions available on v2020 - Debian Buster (10.X)|Versions available on v2017 - Debian Jessie (8.X)|
|---|---|
|`4.4.9`|`4.4.9`|
|`5.2.17`|`5.2.17`|
|`5.3.29`|`5.3.29`|
|`5.4.45`|`5.4.45`|
|`5.5.38`|`5.5.38`|
|`5.6.40`|`5.6.38` `5.6.37`|
|`7.0.33`|`7.0.31` `7.0.32`|
|`7.1.33`|`7.1.21` `7.1.23` `7.1.24` `7.1.26` `7.1.32`|
|`7.2.29` `7.2.31` `7.2.32` `7.2.33` `7.2.34`|`7.2.9` `7.2.11` `7.2.12` `7.2.14` `7.2.22`|
|`7.3.16` `7.3.18` `7.3.20` `7.3.22` `7.3.24` `7.3.26`|`7.3.0` `7.3.1` `7.3.9`|
|`7.4.4` `7.4.6` `7.4.8` `7.4.10` `7.4.12` `7.4.14`|`7.4.0` `7.4.3`|
|`8.0.0` `8.0.1`|`-`|

- Removed minor versions are automatically replaced by the closest minor version—for example, 7.4.4 for 7.4.
- The `bcmath`, `calendar`, `exif`, `ftp`, `soap`, `xmlreader`, `xmlrpc`, and `zip` extensions now load
  automatically. You can remove the explicit loading directives from your _custom php.ini_ files if you want.

### Python

|Versions available on v2020 - Debian Buster (10.X)|Versions available on v2017 - Debian Jessie (8.X)|
|---|---|
|`2.4.6`|`2.4.6`|
|`2.5.6`|`2.5.6`|
|`2.6.9`|`2.6.9`|
|`2.7.17` `2.7.18`|`2.7.15` `2.7.16` `2.7.18`|
|`3.3.7`|`3.3.7`|
|`3.4.10`|`3.4.9` `3.4.10`|
|`3.5.9` `3.5.10`|`3.5.6` `3.5.9`|
|`3.6.10` `3.6.11` `3.6.12`|`3.6.7` `3.6.8` `3.6.10`|
|`3.7.7` `3.7.8` `3.7.9`|`3.7.0` `3.7.1` `3.7.2` `3.7.7`|
|`3.8.2` `3.8.3` `3.8.4` `3.8.5` `3.8.6` `3.8.7`|`3.8.0` `3.8.3`|
|`3.9.0` `3.9.1`|`-`|

- Removed minor versions are automatically replaced by the closest minor version—for example, 3.8.2 for 3.8. If you
  created `virtualenvs` with these versions, then you need to recreate them.

When you change the minor version, you can run the following command rather than recreate the virtual environment:

```sh
python -m venv --upgrade [myenv]/
```

### Ruby

|Versions available on v2020 - Debian Buster (10.X)|Versions available on v2017 - Debian Jessie (8.X)|
|---|---|
|`1.8.7-p374`|`1.8.7-p374`|
|`1.9.3-p551`|`1.9.2-p3201` `1.9.3-p551`|
|`2.0.0-p648`|`2.0.0-p648`|
|`2.1.10`|`2.1.10`|
|`2.2.10`|`2.2.10`|
|`2.3.8`|`2.3.8`|
|`2.4.9` `2.4.10`|`2.4.5`|
|`2.5.7` `2.5.8`|`2.5.3``2.5.5`|
|`2.6.5` `2.6.6`|`2.6.0``2.6.2`|
|`2.7.0` `2.7.1` `2.7.2`|`-`|
|`3.0.0`||

- Removed minor versions are automatically replaced by the closest minor version—for example, 2.6.5 for 2.6.

### Node.js

|Versions available on v2020 - Debian Buster (10.X)|Versions available on v2017 - Debian Jessie (8.X)|
|---|---|
|`6.17.1`|`6.14.4` `6.16.0` `6.17.0`|
|`8.17.0`|`8.11.4` `8.12.0` `8.15.0` `8.15.0`|
|`9.11.2`|`9.11.1`|
|`10.19.0` `10.20.1` `10.23.1`|`10.9.0` `10.12.0` `10.13.0` `10.15.1` `10.15.3`|
|`11.15.0`|`11.0.0` `11.1.0` `11.8.0` `11.12.0`|
|`12.16.1` `12.16.3` `12.20.1`|`12.0.0` `12.14.0`|
|`13.11.0` `13.14.0`|`-`|
|`14.2.0` `14.5.0` `14.11.0` `14.15.1` `14.15.4`|`-`|
|`15.0.0` `15.2.1` `15.6.0`|`-`|

- Removed minor versions are automatically replaced by the closest minor version—for example, 12.16.1 for 12.

### Elixir

|Versions available on v2020 - Debian Buster (10.X)|Versions available on v2017 - Debian Jessie (8.X)|
|---|---|
|`1.11.1` `1.11.2` `1.11.3`|`-`|
|`1.10.2` `1.10.3` `1.10.4`|`-`|
|`1.9.4`|`-`|
|`1.8.2`|`-`|
|`1.7.4`|`1.7.3` `1.7.4`|
|`1.6.6`|`1.5.3` `1.6.6`|

- Removed minor versions are automatically replaced by the closest minor version.

### Java

Java will soon become a major language that you can manage in the administration interface.

- The available versions are now `8.0.41`, `11.0.28`, and `14.0.36`. Versions 7, 9, and 10 are removed.

- The default version becomes `11`. This version runs when you use the `java` binary.

- Until now, to use a specific Java version, you could get the binary from `/usr/lib/jvm`. This is no longer possible.
  You can now force a different version with the `JAVA_VERSION` environment variable. For example, to start version 8,
  run `JAVA_VERSION=8 java`.

## Miscellaneous

- _TLS 1.0_ and _1.1_ are now **disabled by default** for the HTTP protocol, because these old protocols have security
  vulnerabilities. To enable them again, go to **Web > Configuration > SSL**, and then choose the **Old**
  configuration.

- The temporary file directory **(TEMPDIR)** becomes `/home/[account]/admin/tmp` instead of `/tmp`. For example, PHP
  sessions are created in this directory.

- For Node.js, Elixir, and User program sites, the internal IP address (set in the `IP` environment variable) that your
  application must listen on changes to an **IPv6** address. The help text of the website command gives the new IP
  address.

- The `ALWAYSDATA_HTTPD_PORT` and `ALWAYSDATA_HTTPD_IP` environment variables are no longer available. Use `PORT` and
  `IP` instead.

- The `PATH` environment variable now always contains the local paths of the languages—for example, `~/.local/bin` and
  `~/npm-packages/bin`—including in non-login or non-interactive SSH connections, and in your HTTP applications.

- The owner of your home directory `/home/[account]`, previously your username (`[account]`), becomes `root`. The owner
  group is still your username (here, `[account]`), so nothing changes in practice. The permissions of your home
  directory are reset to 0770 accordingly.

- Language binaries are now installed on demand. If you need, for example,
  `/usr/alwaysdata/python/2.7.18/lib/libpython2.7.so`, then make sure that you ran `python` version 2.7.18 at least
  once before.

### Other updates

Many software packages and libraries are updated (our servers switch to Debian Buster from Debian Jessie). Notable
updates include the following:

- Erlang 21.2 (previously 19.2)
- GDAL 2.4 (previously 1.10)
- git 2.20 (previously 2.19)
- Go 1.11 (previously 1.7)
- MapServer 7.4 (previously 7.0)
- Mercurial 4.8 (previously 3.9)
- PROJ 5.2 (previously 4.8)
- QGIS 3.4 (previously QGIS 2.4)

### VPS and dedicated server environment

The following services, when they're installed, are updated:

- _RabbitMQ_, to version 3.7.8
- _Redis_, to version 5.0

We handle upgrades of _MySQL_ (not MariaDB) and _ElasticSearch_ case by case with users.

Only the language versions that are _explicitly used_, either in the **Web > Sites** section or in the **Environment**
section, are now preinstalled on the system. For example, if neither the default Python version (set in **Environment >
Python**) nor any of your sites (**Web > Sites**) uses Python 2.4.6, then this version is no longer preinstalled.
However, it's installed automatically if you create a site with this Python version, or if you change the default
Python version.

## Prepare the migration

You can perform some actions on the 2017 architecture (Debian Jessie 8.X):

- Switch to _Apache 2.4_ in the **Web > Configuration > Apache** tab.

- Change your [TLS configuration](/en/docs/web-hosting/sites/ssl-tls/configure-tls) to the _Intermediate_
  configuration in the **Web > Configuration > SSL** tab.

- In your applications, replace the `ALWAYSDATA_HTTPD_PORT` and `ALWAYSDATA_HTTPD_IP` environment variables with `PORT`
  and `IP`.

- Change the language versions to the _latest minor versions_. You can do this in the **Environment** menu, in your
  sites in **Web > Sites**, or both. For example, you can switch to PHP 7.3.9 instead of PHP 7.3.0.

We strongly recommend that you make these changes in production before you perform the migration.

### Databases

Along with the Buster migration, we provide database migrations. You can
[test](/en/docs/technical-specifications/migrations/perform-migration) them with the **Test the migration** button.
All of your databases and database users are copied to a temporary server that runs the new versions.

Users on shared servers can run these tests along with the Buster migration. The Buster migration closes the other
migrations.

For users of VPS and dedicated servers, the database migration test is tied to the Buster migration. The **Test the
migration** button only **copies** the databases to the test server. For HTTP deployment, see the [Prepare the
migration](/en/docs/technical-specifications/migrations/2020-software-architecture#prepare-the-migration) section.

## Migration process

When you click the **Migrate** button, the process usually starts immediately, but sometimes a few minutes later,
depending on the number of users who migrate at the same time. The migration runs in several successive steps,
**service by service**. For example, your files are migrated before your databases.

- The migration of your files runs first, and makes your websites (which show an _internal error_), your scheduled
  tasks, and your remote access (SSH, FTP, and others) unavailable. However, the downtime is **short** (usually a few
  seconds, longer if you have tens of thousands of files), because your files are **precopied** beforehand.

- During the database migration, **database connections are cut**. Expect an average of 1 minute of downtime per GB of
  data. You might want to set up a _static maintenance page_ on your websites, so that they don't show a generic
  database connection error.

To find out whether the migration is finished, see the _[Tasks](https://admin.alwaysdata.com/task)_ menu (at the top
right of the administration interface).

## Tips and common issues

- Accounts change servers during the migration. DNS propagation can take some time, and you need to update your
  `known_hosts` file to connect with SSH. To do so, run the following command (_replace [account] with the account
  name_):

```sh
ssh-keygen -R ssh-[account].alwaysdata.net
```

- Drupal
  - [CSS and JS file
    precompression](/en/docs/development/marketplace/drupal/#css-js-files-precompression) on versions earlier than
    **8.9**.

- Segmentation fault issues with [psycopg2](https://github.com/psycopg/psycopg2/issues/543).
