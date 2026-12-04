---
title: 2017 software architecture
eleventyNavigation:
  key: 2017 software architecture
  parent: Migrations
---

This migration includes many changes, with the following main goals:

* a global update of preinstalled software
* the simplification of some parts of our software infrastructure

For the oldest shared accounts, this migration also includes the migration to our own hardware infrastructure.

This document describes the main incompatibilities that this migration introduces. We try to be as complete as
possible, but we can't list every change. We strongly recommend that you test the migration to detect as many
incompatibilities as possible.

This document doesn't describe the new features of the 2017 software infrastructure. A dedicated [blog
post](/en/blog/2017-01-24-python-3-6-ruby-2-4-and-others/) covers them.

## General

* You must use the new hostname format for service access, introduced in 2015. The administration interface lists the
  addresses to use in each relevant section. The old formats stop working completely: those that use the
  `alwaysdata.com` domain (for example, `mysql.alwaysdata.com` or `postgresql1.alwaysdata.com`), and those with a
  period between the service name and the account name (for example, `mysql.[account].alwaysdata.net`).

* Several files and directories in each account are moved or deleted. In particular:
  * The 4 default files (`php5.fcgi`, `php5.ini`, `php4.fcgi`, and `php4.ini`) in the `/home/[account]/cgi-bin`
    directory are deleted, and so is the directory if it's then empty.
  * The internal configuration files (`/home/[account]/.env.*` and `/home/[account]/admin/apache`) are moved to a
    `/home/[account]/admin/config` directory.
  * The `/home/[account]/admin/ssl`, `/home/[account]/admin/session`, and `/home/[account]/admin/log/awstats`
    directories are deleted.
  * Logs are now stored in the `/home/[account]/admin/logs` directory, with one subdirectory per type (`http`,
    `apache`, and others). The old log directory (`/home/[account]/admin/log`) is moved to
    `/home/[account]/admin/logs/old`.

## Languages

### PHP

* The `.php4` and `.php5` file extensions are no longer supported: by default, PHP interprets only `.php` files.
  However, you can restore the old behavior with a `.htaccess` file at the root of your account. For example, so that
  PHP interprets `.php5` files, the file must contain the following:

```apache
AddHandler fcgid-script .php5
FCGIWrapper /usr/bin/php-cgi .php5
```

* You can no longer run PHP 4 and PHP 5 at the same time on the same account. PHP 4 is now just a PHP version like any
  other, with no specific behavior.

* Versions 5.5.0, 5.5.1, and 5.5.6 are replaced by 5.5.19.

* The only available PHP binary is `php`. For example, don't use `php-cgi` anymore.

* Non-standard extensions (APC, Xapian, Xdebug, and Mapscript for PHP 5.3 and 5.2, and Fileinfo for 5.2) are removed.
  However, you can [install them yourself](/en/docs/web-hosting/languages/php/extensions/) in your own account.

* Symfony is no longer preinstalled, so you need to [install it manually](/en/docs/web-hosting/languages/php/packages/).

* The `calendar` and `intl` extensions are no longer enabled automatically. If needed, load them explicitly in your
  `php.ini`.

* Some minor compilation options changed.

* The internal Apache directives that configure PHP (in FastCGI) changed. This matters only if you referenced them
  explicitly—for example, if you have a *Custom Apache* site and you copied and pasted the directives from the internal
  Apache configuration. We suggest that you replace your *Custom Apache* sites with *Standard Apache* sites, and put
  your own directives in the *Additional virtual host directives* field (in *Advanced configuration*) or in a
  `.htaccess` file.

### Python

* The only available Python binary is `python`. For example, don't use `python2.6` anymore. In particular, remember to
  replace your shebangs (the first line of a script—for example, `#!/usr/bin/python`) if they don't already use
  `python`.

* The few libraries that were previously preinstalled by default are removed, including Django. So you need to
  [install manually](/en/docs/web-hosting/languages/python/configuration/#environment) all of the libraries that you
  need.

* *WSGI* applications are now served by [uWSGI](http://uwsgi-docs.readthedocs.io/en/latest/) instead of
  [mod_wsgi](https://modwsgi.readthedocs.io/en/develop/). In most cases, this changes nothing for you. If you compiled
  your own mod_wsgi with a *Custom Apache* site, then it keeps working.

* Version 2.5.5 is replaced by 2.5.6, 2.6.6 by 2.6.9, and 3.1 by 3.3.6.

### Ruby

* The only available Ruby binary is `ruby`. For example, don't use `ruby1.8` anymore. In particular, remember to replace
  your shebangs (the first line of a script—for example, `#!/usr/bin/ruby`) if they don't already use `ruby`.

* The few libraries that were previously preinstalled by default are removed, including Ruby on Rails. So you need to
  [install manually](/en/docs/web-hosting/languages/ruby/configuration/#environment) all of the libraries that you
  need.

* *Ruby Rack* and *Ruby on Rails* applications are now served by
  [uWSGI](http://uwsgi-docs.readthedocs.io/en/latest/) instead of [Passenger](https://www.phusionpassenger.com). In
  most cases, this changes nothing for you. If you compiled your own Passenger with a *Custom Apache* site, then it
  keeps working.

* Versions 1.8.6 and 1.8.7 are replaced by 1.8.7-p374, and 1.9.2 by 1.9.2-p320.

## Databases

### MySQL

We replace MySQL with MariaDB 10.1, which is fully compatible with MySQL. MariaDB 10.1 matches MySQL 5.6, or even 5.7.
For more information about compatibility, see
<https://mariadb.com/kb/en/mariadb/mariadb-vs-mysql-compatibility/>.

### PostgreSQL

We upgrade PostgreSQL to version 9.6:
<https://www.postgresql.org/docs/9.6/static/release.html>

We also upgrade PostGIS to 2.3:
<http://postgis.net/docs/manual-2.3/PostGIS_Special_Functions_Index.html#NewFunctions>

### MongoDB

We upgrade MongoDB to version 3.2:
<https://docs.mongodb.com/manual/release-notes/>

Warning: the authentication mechanism changes. Users with full permissions have the `readWrite` role, and users with
read-only permissions have the `read` role.

### CouchDB

We upgrade CouchDB to version 1.6: <https://docs.couchdb.org/en/stable/whatsnew/1.6.html#version-1-6-0>

## Miscellaneous

### Apache

* [Apache](https://httpd.apache.org) is upgraded to version 2.2.32.

* The `index.htm`, `index.cgi`, `index.pl`, and `index.xhtml` files are no longer considered indexes. Only `index.php`
  and `index.html` are, and `index.php` now takes priority over `index.html`.

* If no index file is present, then a *Forbidden* error page is shown instead of the file list. To list files again,
add the `Options +Indexes` directive to a *.htaccess* file.

* The `mod_dav_svn`, `mod_wsgi`, and `Passenger` modules are removed.

* The files of the other modules are moved, but the migration automatically changes the path of the `LoadModule`
  directives in the *Custom Apache* sites that reference them. So you don't need to worry about it.

### Other updates

Many applications and libraries are also updated. They're too many to list, but the most notable ones that can cause
incompatibilities include the following:

* Erlang 19.1 (previously 15.b)
* Haskell 7.10 (previously 6.8)
* GDAL 1.10 (previously 1.5)
* git 2.9 (previously 1.8)
* ImageMagick 6.8 (previously 6.5)
* Java JRE 7 and 8 (previously 6)
* Lua 5.3 (previously 5.1)
* MapServer 7.0 (previously 5.6)
* Mercurial 3.9 (previously 1.3)
* OCaml 4.01 (previously 3.10)
* Perl 5.20 (previously 5.10)
* PROJ 4.8 (previously 4.7)
* Subversion 1.8 (previously 1.6)
* Texlive 2014 (previously 2007)

### VPS and dedicated server environment

The following services, installed on request, are also updated:

* RabbitMQ is upgraded to version 3.5.
* Redis is upgraded to version 3.2.
* Elasticsearch is upgraded to version 5.5.

### Removal of old libraries

If you compiled your own applications, then they might be linked to libraries or versions that no longer exist
(because of an ABI change). Your applications, or some of their features, can then stop working. In that case,
recompile these applications.

The libraries that are most likely to be affected include the following:

* [OpenSSL](https://www.openssl.org). However, version 0.9.8 stays installed alongside version 1.0.2, so your
  applications keep working. Because version 0.9.8 is old, we strongly recommend that you still recompile your
  applications so that they use a recent version of OpenSSL.
* libreadline

## HTTP server IP address change

For some shared users who are still hosted on our old hardware infrastructure, the IP address of their HTTP server
changes. If this applies to you, then the migration details page in the administration interface says so. If you use
our DNS servers or a CNAME, then you don't need to do anything. However, if you manually set an A or AAAA DNS record,
then you need to change it after the migration to point to the new IP addresses.

The old IP addresses keep working for several more weeks (as a *reverse proxy*), but using them slightly increases the
latency of your sites and the risk of outages. So we strongly recommend that you change them as soon as possible.

## Test the migration

We strongly recommend that you test the migration before the actual migration, to make sure that your applications
keep working, and to fix them if they don't.

### SSH access

You can connect to your account with SSH on a temporary server. This server runs the 2017 software architecture, but
**it accesses your real files**, not a copy. So any change that you make applies immediately to your account.

SSH access can be slower than on the usual SSH server. This slowness is a consequence of the test, and it disappears
after the actual migration.

### HTTP access

You can test your sites in several ways:

* Access them with the usual URL, followed by the `.migration.alwaysdata.net` suffix. For example, if your site is
  normally accessible at `www.example.org`, then you can access it on the test infrastructure at
  `www.example.org.migration.alwaysdata.net`.
Warning: the SSL certificate returned for `*.migration.alwaysdata.net` isn't valid, so you need to explicitly allow it
in your browser. This applies only to the migration test, not to the actual migration, for which certificates don't
change.
Warning: some applications redirect to the nominal URL, which prevents you from testing them with this method.

* Use a browser extension that lets you force the `Host` header (that is, the requested site)—for example, the
  [Virtual Hosts](https://chrome.google.com/webstore/detail/virtual-hosts/aiehidpclglccialeifedhajckcpedom) extension
  for Chrome. Connect to the address of the test HTTP server (for example, `migration-test1.paris1.alwaysdata.com`), but
  request the address of your site.

* Edit your `hosts` file to force the use of the IP address of the test HTTP server to connect to your sites. You can
  edit the file directly, or use a browser extension—for example, HostAdmin for Firefox.

Your applications then start on a temporary server that runs the 2017 software infrastructure, as if the migration had
happened. As with SSH, the account files that this server accesses are your real files. Access can also be slower, so
ignore any slowness.

Warning: the internal configuration of your alwaysdata account on this temporary server is generated when you run the
test migration. It doesn't change afterward. For example, if you run the test migration while the PHP version set in
your environment is 5.6.27, and then you change this version, then the change doesn't apply to the temporary migration
server. To apply the change, run a test migration again. The same applies to changes that you make in the Web > Sites
section.

### Databases

When you run the test migration, all of your databases and database users are copied to a temporary server that runs
the new versions. You can then access your copied data on this server with your usual credentials to run your tests.
Unlike the files that the SSH and HTTP servers use, here you work on a copy of your data. Each time that you run the
test migration, new copies overwrite your previous copies.

## Migration help

### General strategy

You might want to take advantage of the migration to make drastic changes to your web applications, their
configuration, or their deployment. Instead, we recommend that you make as few changes as possible so that the
migration succeeds (after you test it), and make major changes only afterward, when your account is on the new
infrastructure.

The main benefit of this approach is that, after your account is on the new infrastructure, you can use new options
and much simpler deployment methods, especially with Python and Ruby. For example, if you compiled your own interpreter
or your own Apache modules (mod_wsgi or Passenger), then you probably won't need them after your account is on the new
infrastructure.

### You have references to the PHP-related Apache configuration

You have references to the internal PHP configuration, either in a `.htaccess` file or in a *Custom Apache* site (maybe
you copied parts of the configuration from the `sites.conf` file). For example, you have references to
`application/x-httpd-fastphp5`.

Because our internal PHP configuration changed, your configuration stops working. If you use PHP and a *Custom Apache*
site, then we recommend that you convert it to a *Standard Apache* site, and add your specific Apache directives either
in a `.htaccess` file or in the *Additional virtual host directives* field.

### Error: "cannot open shared object file: No such file or directory"

This error means that a system library is missing. Most of the system libraries updated on the new infrastructure stay
compatible with the old versions (because the ABI stays the same), but some don't (the ABI version changes). If your
applications depend on these libraries, then they can no longer find them.

The following libraries are affected:

* [libgmp](https://gmplib.org)
* libreadline
* [libtiff](http://www.libtiff.org/)

Applications usually don't use these libraries directly, but through dependencies (Python module, Ruby gem, or PHP
extension). If you recompile these modules on the new infrastructure, then they usually use the new version of the
library, but they no longer work on the old infrastructure.

Another solution is sometimes possible: when you compile the module, disable some features so that it doesn't use the
library. For example, you can compile the [Pillow](https://python-pillow.github.io/) module without TIFF support as
follows:

```sh
pip install Pillow --global-option="build_ext" --global-option="--disable-tiff"
```

### Migrate a FastCGI Python application

You have a Python application (for example, one that uses [Django](https://www.djangoproject.com/)) that runs with
FastCGI, with a `.htaccess` file and a `.fcgi` script. FastCGI keeps working on the new infrastructure as before, but
if you don't use a virtualenv, then you need to install the system Python libraries manually, because they're no longer
preinstalled on the new infrastructure.

* With SSH, install all of the libraries that you need—for example:

    ```sh
    mkdir /home/[account]/python_libs; PYTHONPATH=/home/[account]/python_libs easy_install --always-copy --install-dir /home/[account]/python_libs Django==1.6 flup==1.0.3.dev-20110405 psycopg2==2.0.11
    ```

* In your `.fcgi` file, replace the shebang (the first line), usually `#!/usr/bin/python`, with
  `#!/usr/bin/eval PYTHONPATH=/home/[account]/python_libs python`, where `[account]` is the name of your account.

### You use your own mod_wsgi module

You compiled your own Python interpreter and the [mod_wsgi](https://modwsgi.readthedocs.io/en/develop/) module, which
you use with a *Custom Apache* site. Make sure that you set the *WSGIPythonHome* Apache directive. Otherwise, you can
get errors on the new infrastructure—for example:

```txt
ImportError: No module named _sysconfigdata_nd
```

If your Python interpreter is in the `/home/[account]/python` directory, then you must use the following directive:

```apache
WSGIPythonHome /home/[account]/python
```

### You use the system mod_wsgi module

You have a *Custom Apache* site that loads the `/usr/lib/apache2/modules/mod_wsgi.so-2.6` system module. As stated
above, this module disappears on the new infrastructure (in favor of WSGI). To simplify the migration, you can do the
following:

* Download the <https://files.alwaysdata.com/migrations/software-2017/mod_wsgi.so-2.6> file to your account:

    ```sh
    wget https://files.alwaysdata.com/migrations/software-2017/mod_wsgi.so-2.6
    ```

* In the directives of your *Custom Apache* site, replace the `/usr/lib/apache2/modules/mod_wsgi.so-2.6` path with the
  path of the downloaded file in your account—for example, `/home/[account]/mod_wsgi.so-2.6`.
