---
title: Enable the HTTP cache on WordPress
eleventyNavigation:
  key: WordPress and HTTP cache
  parent: Customization
  order: 6
---

1. In the WordPress administration interface, install the
   [WP Super Cache](https://wordpress.org/plugins/wp-super-cache/) plugin. Activate the plugin, and then enable caching
   in its settings:

   ![](images/activate-wp-cache.png)

   You can change several settings later.

2. Enable the [HTTP cache](/en/docs/web-hosting/sites/customizing/http-cache/) on the site in **Web > Sites > Edit the
   [site] - ⚙️ > Cache**.

3. Check that the cache is enabled:

- On the WordPress home page, open the developer tools of your browser, and then open the *Network* tab. Search for the
  `Age` header.

![](images/result.png)

- Or use `curl -I`:

```sh
$ curl -I https://httpcache.alwaysdata.net
HTTP/2 200
date: Wed, 01 Dec 2021 16:04:55 GMT
server: Apache
vary: Accept-Encoding,Cookie

cache-control: max-age=3, must-revalidate

content-type: text/html; charset=UTF-8
via: 2.0 alproxy
```

If your site returns the `cache-control: max-age=0` header, then the site isn't cached.
