---
title: Install a PHP package
eleventyNavigation:
  key: Install a PHP package
  parent: PHP
  order: 4
---

## Manage packages

PHP has several tools to install packages.

### Composer

[Composer](https://getcomposer.org/) installs a set of dependencies locally. It's preinstalled on alwaysdata.

To install the dependencies listed in the `composer.json` file, do the following:

1. To use *Composer 2* (latest versions), run one of the following commands:

   ```sh
   composer install
   ```

   or

   ```sh
   composer2 install
   ```

2. To use *Composer 1*, run the following command:

```sh
composer1 install
```

### PEAR

[PEAR](https://pear.php.net/) is one of the oldest package management tools for PHP. It isn't preinstalled, but you can
download it and then run it:

```sh
wget http://pear.php.net/go-pear.phar
php go-pear.phar
```

> [!NOTE]
> The PHP executable set in the PEAR binaries doesn't take into account the required preloaded extensions, such as XML.
> Change these paths: replace `/usr/alwaysdata/php/[VERSION]/bin/php` with `/usr/bin/php`.
