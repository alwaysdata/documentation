---
title: Drupal
eleventyNavigation:
  key: Drupal
  parent: Marketplace
  order: 2
---

## Common issues

### Precompression of CSS and JS files

If you use a Drupal version earlier than **8.9** with precompression of CSS and JS files, then
[apply this patch](https://www.drupal.org/files/issues/2019-01-02/3023545-mod_brotli.patch) to fix
[a bug related to Brotli compression](https://www.drupal.org/project/drupal/issues/2960808).

## Other information

Our WAF offers a [specific profile](/en/docs/web-hosting/sites/customizing/waf/#available-profiles) for Drupal.
