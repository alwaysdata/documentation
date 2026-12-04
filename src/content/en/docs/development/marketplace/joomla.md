---
title: Joomla
eleventyNavigation:
  key: Joomla
  parent: Marketplace
  order: 2
---

## Common issues

### ERR_CONTENT_DECODING_FAILED error on static files

The *Gzip Page Compression* option is incompatible with our default Apache configuration, which **already** compresses
content on the fly. To fix the error, delete the last section of the `.htaccess` file at the root of the site.
