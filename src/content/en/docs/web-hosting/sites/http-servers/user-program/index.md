---
title: Use the User program type
eleventyNavigation:
  key: User program
  parent: HTTP servers
  order: 3
---

To run a web program that doesn't use one of the other site types, use the _User program_ type.

You can use it for [Erlang](https://www.erlang.org/), [Go](/en/docs/web-hosting/languages/go/),
[Java](/en/docs/web-hosting/languages/java/), [Lua](/en/docs/web-hosting/languages/lua/),
[Rust](/en/docs/web-hosting/languages/rust/), [Scala](https://www.scala-lang.org/), and many other languages.[^1]

Go to the **Web > Sites > Add a site** menu.
![](images/admin-panel_sites-list.png)

- Name: display name in the administration interface, for information only
- Addresses: the addresses to reach your site (`*.example.org` for _catch-all_ addresses)

![](images/admin-panel_add-site-general.png)

- Type: User program
- Command: the command that starts the program. The HTTP server of your program must listen on the IP address and the
  port given in the help text.
- Working directory
- Environment: the environment variables that the program needs to run

![](images/admin-panel_user-program.png)

> [!TIP] Tip
> Before you set up the site, you can test that the program starts with [SSH](/en/docs/web-hosting/remote-access/ssh/).

If the program doesn't start, then the _sites_ logs in the `/home/[account]/admin/logs/sites/` directory can help you.

[^1]: For example, you can use [Nginx](https://www.nginx.com/), [LiteSpeed](https://www.litespeedtech.com/), or [Varnish](https://varnish-cache.org/) on _alwaysdata_ servers. You install and configure them yourself.
