---
title: Add a site
eleventyNavigation:
  key: Add a site
  parent: Sites
  order: 1
---

Go to the **Web > Sites > Add a site** menu.
![List of sites](images/admin-panel_sites-list.png)

> [!TIP] Tip
> If you start from scratch, then you can use our [marketplace](/en/docs/development/marketplace/) in
> **Web > Sites > Install an application**.

## Addresses

You **must** add all of the addresses in this menu to make them accessible as sites:

- For example, to access a site on *www\.example.org* and *example.org*, add both addresses.
- Adding your domain in the **Domains** menu isn't enough either, even for a domain that uses our
  [DNS servers](/en/docs/domains/dns-management/).

Also, if the domain doesn't use our DNS servers, then [create DNS
records](/en/docs/web-hosting/sites/use-external-addresses/) at the DNS provider.

![General](images/admin-panel_add-site-general.png)

> [!NOTE]
> Adding the site doesn't create the *root directory*. Create it through [remote access](/en/docs/web-hosting/remote-access/).

To create a catch-all, enter `*.example.org`.

## Configuration

The configuration is specific to each type of site:

- [PHP](/en/docs/web-hosting/languages/php/)
- [Python WSGI](/en/docs/web-hosting/languages/python/)
- [Ruby Rack](/en/docs/web-hosting/languages/ruby/)
- Ruby on Rails <= 2.x
- [Node.js](/en/docs/web-hosting/languages/nodejs/)
- [Elixir](/en/docs/web-hosting/languages/elixir/)
- [Deno](/en/docs/web-hosting/languages/deno/)
- [.NET](/en/docs/web-hosting/languages/dotnet/)
- [Java](/en/docs/web-hosting/languages/java/)
- [Redirection](/en/docs/web-hosting/sites/http-servers/redirect/)
- Reverse proxy: sets up a reverse proxy to a URL
- [Static files](/en/docs/web-hosting/sites/http-servers/static-files/): serves static sites or files
- [Custom Apache](/en/docs/web-hosting/sites/http-servers/apache-custom/): lets you fully configure your Apache server
- [User program](/en/docs/web-hosting/sites/http-servers/user-program/): runs any web server

[Apache](https://httpd.apache.org/) serves PHP, Static files, and Custom Apache sites. Python WSGI, Ruby Rack, and Ruby
on Rails <= 2.x sites use [uWSGI](https://uwsgi-docs.readthedocs.io/en/latest/).

## SSL

![Redirect HTTP requests to HTTPS](images/admin-panel_add-site-ssl.png)
See [SSL](/en/docs/web-hosting/sites/ssl-tls/redirect-http-to-https/).

## WAF

![Configure the web application firewall](images/admin-panel_add-site-waf.png)
See [WAF](/en/docs/web-hosting/sites/customizing/waf/).

## Cache

![Set up the HTTP cache](images/admin-panel_add-site-cache.png)
See [Cache](/en/docs/web-hosting/sites/customizing/http-cache/).

## Logs

![Customize HTTP logs](images/admin-panel_add-site-logs.png)
See [Logs](/en/docs/web-hosting/sites/customizing/formatting-http-logs/).

## Advanced

![](images/admin-panel_add-site-advanced.png)

> [Idle time](/en/docs/web-hosting/sites/misc/#idle-time)

---

HTTP logs are available in the `/home/[account]/admin/logs/http/` directory. *Site* logs, which record the starts,
stops, and malfunctions of the upstream web servers, are available in `/home/[account]/admin/logs/sites/`. The
administration interface shows an extract of these logs, and of the Apache and uWSGI logs (**Logs** - 📄).
