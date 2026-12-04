---
layout: layouts/indexed.njk
title: DNS management
eleventyNavigation:
  key: DNS management
  parent: Domains
  order: 4
---

You can manage your DNS with a standard system, directly in the **Domains** tab.

To use our DNS servers, set `dns1.alwaysdata.com` and `dns2.alwaysdata.com` at your registrar.

- [API resource](https://api.alwaysdata.com/v1/record/doc/)

> [!NOTE]
> The [SOA record](https://en.wikipedia.org/wiki/SOA_record) includes a 32-bit serial number (from 1 to 4294967295).
> We don't follow the *convention* of setting it in a date format, which dates from a time when zone files were edited
> by hand. Not following this convention *must not* be considered an error.
