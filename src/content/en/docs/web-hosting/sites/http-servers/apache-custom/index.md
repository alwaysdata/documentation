---
title: Use the Custom Apache type
eleventyNavigation:
  key: Custom Apache
  parent: HTTP servers
  order: 8
---

The Custom Apache type runs sites that the Apache server serves but that don't use PHP or HTML.

> [!WARNING] Warning
> If you only want to add global directives to Apache, then edit its
> [configuration](/en/docs/web-hosting/sites/http-servers/configure-apache/) in **Web > Configuration > Apache**.

Go to the **Web > Sites > Add a site** menu.
![](images/admin-panel_sites-list.png)

- Name: display name in the administration interface, for information only
- Addresses: the addresses to reach your site (`*.example.org` for _catch-all_ addresses)

![](images/admin-panel_add-site-general.png)

- Type: Custom Apache
- Global directives: directives global to all of the sites that Apache serves
- Virtual host directives: Apache directives for this site

![](images/admin-panel_apache-custom.png)

All of the changes apply to the `/home/[account]/admin/config/apache/sites.conf` file. The Apache error logs are in
`/home/[account]/admin/logs/apache/apache.log`.
