---
title: Configure a PHP application with Memcached
eleventyNavigation:
  key: Configure a PHP application with Memcached
  parent: Memcached
---

## Configuration

To use Memcached with PHP, [install a PECL
extension](/en/docs/web-hosting/languages/php/extensions/#from-pecl) on your account through
[SSH](/en/docs/web-hosting/remote-access/ssh/).

```sh
ad_install_pecl memcached
```

Then [add the extension to your
`php.ini`](/en/docs/web-hosting/languages/php/configuration/#settings-php-ini) file:

```ini
extension=/home/[account]/path/to/memcached-[VERSION].so
```

> [!WARNING] Warning
> `[VERSION]` is the major PHP version that the extension was installed with. By default, this is the version set in
> the **Environment** menu, which SSH uses. You can install the extension with [another PHP
> version](/en/docs/web-hosting/languages/php/troubleshooting/#use-different-versions-over-ssh).
