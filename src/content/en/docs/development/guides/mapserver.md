---
title: MapServer CGI
eleventyNavigation:
  key: MapServer CGI
  parent: Guides
  order: 1
---

[MapServer](https://mapserver.org/) is a platform for publishing spatial data and interactive mapping applications on
the web.

In this example, you use [SSH access](/en/docs/web-hosting/remote-access/ssh/) with the following information:

- Account name: `[account]`
- MapServer installation directory: `/home/[account]/mapserver`

> [!NOTE]
> Adjust these values to your needs.

1. Create the symbolic link:

   ```sh
   [account]@ssh:~/mapserver$ ln -s /usr/lib/cgi-bin/mapserv mapserv
   ```

2. Create a `.htaccess` file that contains the following:

```apache
Options +ExecCGI
SetHandler cgi-script
```

- [MapServer CGI](https://mapserver.org/cgi/)
