---
title: Configure PHP
eleventyNavigation:
  key: Configure PHP
  parent: PHP
  order: 1
---

## Supported versions

| |
| --- |
| 8.6 \| 8.5 \| 8.4 \| 8.3 \| 8.2 \| 8.1 \| 8.0 |
| 7.4 \| 7.3 \| 7.2 \| 7.1 \| 7.0 |
| 5.6 \| 5.5 \| 5.4 \| 5.3 \| 5.2 |
| 4.4 |

You can change the default version in the administration interface, in **Environment > PHP**. For example, this version
runs when you start `php`.

Versions aren't necessarily [already installed](/en/docs/web-hosting/languages/#versions).

## Settings (php.ini)

The default `php.ini` file enables several essential extensions and sets some basic parameters. This file is readable
at `/home/[account]/admin/config/php/php.ini`. For an account that uses PHP 8.2, the file contains the following:

```ini
; Core settings
max_execution_time = 120
max_input_time = 60
memory_limit = 256M

post_max_size = 256M
upload_max_filesize = 256M

output_buffering = 4096
expose_php = Off
default_socket_timeout = 10
date.timezone = "Europe/Paris"

log_errors = On
error_log = /home/test/admin/logs/php/php.log
ignore_repeated_errors = On
ignore_repeated_source = On


mysql.default_socket = /run/mysqld/mysqld.sock

session.save_path = /home/test/admin/tmp
upload_tmp_dir = /home/test/admin/tmp

; Extensions
extension_dir = "/usr/alwaysdata/php/8.2/lib/php/extensions/no-debug-non-zts-20220829"

extension = ctype.so
extension = curl.so
extension = dom.so
extension = gd.so
extension = gettext.so
extension = iconv.so
extension = json.so
extension = mbstring.so
extension = openssl.so
extension = posix.so
extension = simplexml.so
extension = tokenizer.so
extension = xml.so
extension = xmlwriter.so
extension = xsl.so
extension = zip.so
extension = zlib.so

extension = mysqli.so
extension = pgsql.so
extension = pdo.so
extension = pdo_mysql.so
extension = pdo_pgsql.so

extension = fileinfo.so
extension = phar.so

; Zend extensions
zend_extension = /usr/alwaysdata/php/8.2/lib/php/extensions/no-debug-non-zts-20220829/opcache.so
opcache.lockfile_path = /home/test/admin/tmp
```

To change this `php.ini` file, go to **Environment > PHP**, or to the site in **Web > Sites**. The directives that you
set are added to the initial `php.ini` file, so they can override the default values. There's no limit on what you can
set: all PHP options are available.

You can also create `.user.ini` files to apply settings to specific directories only.

## HTTP deployment

To make a PHP application available on the web, create a site of the **PHP** type in **Web > Sites** in the
administration interface.

![](images/php-type.png)

### Manage versions

If you manage PHP versions per site, then RAM usage increases, because the sites can't share PHP processes. So we
recommend that you do the following:

- Manage PHP at the account level, in **Environment**.
- Use few different versions per account.
- If you need several versions and many sites use the same version, then group their php.ini settings in the global
  php.ini file, and switch these sites to the default PHP version.
