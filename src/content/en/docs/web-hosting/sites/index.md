---
layout: layouts/indexed.njk
title: Sites
eleventyNavigation:
  key: Sites
  parent: Web hosting
  order: 1
---

To make an address hosted at alwaysdata accessible over HTTP or HTTPS, you **must** declare it in **Web > Sites**.
Choose the [language](/en/docs/web-hosting/languages/) or type that you want, and then configure it.

You can have as many sites as you want on a single account. However, this creates a security risk, because isolation
applies at the account level.

The administration interface shows an extract of the logs (**Logs** - 📄), and the **Advanced > Processes > Web** menu
shows the running processes.

> [!NOTE]
> If your script needs to allow some IP addresses, then allow these [IP address ranges](/en/docs/technical-specifications/ip-ranges/).

- [API resource](https://api.alwaysdata.com/v1/site/doc/)
- [Restore a site](/en/docs/web-hosting/backups/restore-a-site/)
