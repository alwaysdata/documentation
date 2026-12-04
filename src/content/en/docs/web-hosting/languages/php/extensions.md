---
title: Install a PHP extension
eleventyNavigation:
  key: Install a PHP extension
  parent: PHP
  order: 3
---

Replace `[extension]` with the name of the extension to install.

## Manage extensions

A PHP extension is a file with the `.so` extension. To load it, add it to your `php.ini` file, in **Environment > PHP**
or for a site in **Web > Sites**.

> [!CAUTION] Warning
> Some extensions load with the `zend_extension` directive instead of `extension`. The publisher of the extension tells
> you when to use this directive.

<!-- -->

> Extensions depend on the major version of PHP. For example, a `.so` file compiled for PHP 5.5 doesn't work with PHP
> 5.6: **you must recompile it**.

The following sections describe how to get new extensions. Run all of the commands over
[SSH](/en/docs/web-hosting/remote-access/ssh/).

### Extensions included in PHP

PHP includes many standard extensions, and alwaysdata preloads several of them by default. To list all of the available
extensions, run the following command:

```sh
ls $(php-config --extension-dir)
```

To list the extensions that are already loaded on your account, run the following command:

```sh
grep extension /home/[account]/admin/config/php/php.ini
```

To load an extension included in PHP, you don't need to specify the full directory. The file name is enough:

```ini
extension = [extension].so
```

> Examples: `imap`, `intl`.

### From PECL

You can install many extensions from [PECL](https://pecl.php.net/). To install an extension, we recommend our own
script, `ad_install_pecl`. It downloads, configures, and compiles an extension:

```sh
ad_install_pecl [extension]
```

The command generates a new `.so` file in the current directory. At the end, the script gives a path to add to the
`php.ini` file. For example, if you run the script at the root of the account, then the path is the following:

```ini
extension = /home/[account]/[extension].so
```

`/home/[account]/[extension].so` is the absolute path to your extension.

You can also use the usual commands (`phpize`, `make`) instead of our script.

> Examples of frequently requested PECL extensions: `apcu`, `imagick`, `memcached`, `ssh2`, `yaml`.

### From the publisher website

You can download some extensions in precompiled form (`.so` file) directly from the publisher website. If the publisher
offers a choice, then download the Linux 64-bit version. For example:

- [ionCube](https://www.ioncube.com/loaders.php)
- [SourceGuardian](https://www.sourceguardian.com/loaders.html)
- [Zend Guard](http://www.zend.com/en/products/guard/downloads#Linux)

Then, add the absolute path to the `php.ini` file. For example, if you download the extension to the root of the
account, then add the following line:

```ini
extension = /home/[account]/[extension].so
```

### From distribution packages

Some extensions are difficult or even impossible to compile manually. You can get a `.so` file from Linux distribution
packages—for example, [Debian](https://www.debian.org/distrib/packages):

```sh
wget http://ftp.debian.org/debian/pool/main/m/mapserver/php5-mapscript_7.0.4-1~bpo8+1_amd64.deb
dpkg-deb -x php5-mapscript_7.0.4-1~bpo8+1_amd64.deb .
```

Then, add the absolute path to the `php.ini` file. For example, if you download the extension to the root of the
account, then add the following line:

```ini
extension = /home/[account]/[extension].so
```
