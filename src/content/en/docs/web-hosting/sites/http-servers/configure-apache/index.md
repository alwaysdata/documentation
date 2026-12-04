---
title: Edit the configuration of your Apache server
eleventyNavigation:
  key: Configure Apache
  parent: HTTP servers
  order: 7
---

[Apache](http://httpd.apache.org/) 2.4 is available on our servers. To add global directives to your Apache
configuration, go to **Web > Configuration > Apache**.
![](images/admin-panel_apache.png)

All of the changes made in the *Apache global directives* field apply to the
`/home/[account]/admin/config/apache/sites.conf` file. The Apache error logs are in the
`/home/[account]/admin/logs/apache/apache.log` file. The administration interface shows an excerpt of these logs
(Logs - 📄).

Apache serves sites of the PHP, Static files, and Custom Apache types.

- [Apache 2.4 documentation](http://httpd.apache.org/docs/2.4/)
- [.htaccess file](/en/docs/web-hosting/sites/http-servers/htaccess-file/)

## Install a module

After you compile the `.so` file and add it to your [file space](/en/docs/web-hosting/remote-access/), add this line to
the global directives:

```apache
LoadModule <MODULE> /home/[account]/path/to/the/module.so
```

- [GeoIP](/en/docs/development/guides/geoip/)
