---
title: Miscellaneous questions
eleventyNavigation:
  key: Sites - Miscellaneous questions
  parent: Sites
  order: 98
---

## Default HTTP site

This option is specific to [Private Clouds](/en/docs/admin-billing/billing/private-cloud-prices/). You set it in the
**HTTP** menu of the server. It sets a site that receives the requests that reach the server for an address that isn't
defined in the alwaysdata administration interface. This site replaces the default "*Site not found*" response.

This option is useful when addresses point to the server at the DNS level but aren't declared in **Web > Sites**—for
example, for a site with a very high number of addresses that you don't want to declare all in **Sites**, or for an
address that you forgot.

## Idle time

You set the idle time in the **Web > Sites > Edit the [site] - ⚙️ > Advanced** menu. The default is 30 minutes.

The process of a site starts with the first request received. It's
[stopped](/en/docs/technical-specifications/execution-environment/#processes) if no request arrives during the idle
time, and then restarts automatically with the next request. A site never runs as several simultaneous instances, even
during a restart.

To prevent an application from ever stopping because of inactivity, set the value to `0`.

However, there's *no guarantee* that an application runs permanently: it starts only with the first request received,
and it can stop at any time—for example, during maintenance on our side. If a web application *must* run 24/7, then
create a [service](/en/docs/web-hosting/services/) and a
[Reverse proxy](/en/docs/web-hosting/sites/add-a-site/#configuration) site for its web access.
