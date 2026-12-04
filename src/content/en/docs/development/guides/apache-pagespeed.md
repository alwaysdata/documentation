---
title: Apache PageSpeed
eleventyNavigation:
  key: Apache PageSpeed
  parent: Guides
  order: 1
---

[PageSpeed](https://www.modpagespeed.com/) automatically optimizes your website. It rewrites the resources of your
webpages to apply web performance [best
practices](https://developers.google.com/speed/docs/best-practices/rules_intro). You must install **Apache
mod_pagespeed** on the account.

Because of the specifics of our infrastructure, the PageSpeed installation script doesn't work on our servers. Follow
the steps below instead.

In this example, we use [SSH access](/en/docs/web-hosting/remote-access/ssh/) with the following information:

- Account name: `[account]`
- PageSpeed directory: `/home/[account]/pagespeed/`
- Apache 2.4

> [!NOTE]
> Adjust these values to your needs.

## Step 1: Download

```sh
[account]@ssh:~/pagespeed$ wget https://dl-ssl.google.com/dl/linux/direct/mod-pagespeed-stable_current_amd64.deb
[account]@ssh:~/pagespeed$ dpkg -x mod-pagespeed-stable_current_amd64.deb .
```

The package contains two modules: one for Apache 2.2 and one for Apache 2.4.

## Step 2: Edit the Apache configuration

In **Web > Configuration > Apache**, add:

```apache
LoadModule pagespeed_module          "/home/[account]/pagespeed/usr/lib/apache2/modules/mod_pagespeed_ap24.so"
ModPagespeedFileCachePath            "/home/[account]/pagespeed/cache/pagespeed/"
ModPagespeedFileCacheSizeKb          102400
ModPagespeedFileCacheCleanIntervalMs 3600000
ModPagespeedFileCacheInodeLimit      500000
```
