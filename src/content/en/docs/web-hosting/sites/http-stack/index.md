---
title: HTTP stack
eleventyNavigation:
  key: HTTP stack
  parent: Sites
  order: 4
---

All of our servers run a front-end reverse proxy. This reverse proxy listens to incoming HTTP requests, and then it does
the following:

- Starts the HTTP servers and programs [defined](/en/docs/web-hosting/sites/add-a-site/) to serve your data.
- Returns the right [SSL certificate](/en/docs/web-hosting/sites/ssl-tls/certificates-priorities/).
- Logs the HTTP requests. These logs are available in the [`/home/[account]/admin/logs` directory](/en/docs/web-hosting/remote-access/admin-directory/#logs).

It also handles the [web application firewall (WAF)](/en/docs/web-hosting/sites/customizing/waf/) and the [HTTP
cache](/en/docs/web-hosting/sites/customizing/http-cache/), which you can enable in **Web > Sites**.

![](images/http-stack.png)

 We add the following *headers*:

- `X-Forwarded-Proto`: `http` or `https`, depending on whether the connection uses HTTP or HTTPS. The reverse proxy
  accesses the web servers over HTTP, whether the browser connection uses HTTP or HTTPS.
- `X-Forwarded-For` and `X-Real-IP`: the IP address of the user.

If incoming requests contain these *headers*, then the reverse proxy removes them.

The reverse proxy supports HTTP/1 and HTTP/2. It sets no limit on duration, size, or number of simultaneous connections
([Limits](/en/docs/technical-specifications/limits/)).

---
Icons: The Noun Project
