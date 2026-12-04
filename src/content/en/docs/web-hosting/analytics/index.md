---
title: Statistics
eleventyNavigation:
  key: Statistics
  parent: Web hosting
  order: 8
---

From the raw HTTP logs (`/home/[account]/admin/logs/http`), we generate *real-time* statistics of unique
visits[^1]. They are available in the **Web > Analytics** section.

![](images/stats-panel.png)

You can show the graph for each site or for the whole account.

On the [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/), a server-level graph is available in the
**HTTP > Analytics** menu.

## Customize statistics

Our platform relies only on HTTP logs and provides a simple interface. You can't add custom parameters to it.

Instead, install your own web analytics software: you can install [Matomo](https://matomo.org/) from our
[marketplace](https://www.alwaysdata.com/en/marketplace/). If you already have an alwaysdata account, then go to the
**Web > Sites > Install an application** menu to install it.

[^1]: Estimate based on the IP address: after a few minutes without requests, the same IP address counts as a new unique visit.
