---
title: Implement HSTS
eleventyNavigation:
  key: Implement HSTS
  parent: SSL/TLS
  order: 8
---

The [HTTP Strict Transport Security](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) policy protects users
by telling browsers that they must use a secure connection to interact with the web server.

To set it up, add `headers`.

## Apache

- Add it for all of the Apache sites of the account with the global directives (**Web > Configuration > Apache**
  menu):

```txt
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
```

- Or add it for each site at the start of the `.htaccess` file at the root of the site:

```txt
<IfModule mod_headers.c>

Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"

</IfModule>
```

## uWSGI

Add the following to the additional uWSGI settings (**Web > Sites > Edit the [site] - ⚙️ > Advanced configuration**
menu):

```txt
plugins = router_redirect
route-if-not = equal:${HTTPS};on redirect-permanent:https://${HTTP_HOST}${REQUEST_URI}
route-if = equal:${HTTPS};on addheader:Strict-Transport-Security: max-age=31536000
```

- [Documentation](https://uwsgi-docs.readthedocs.io/en/latest/Snippets.html)

## Node.js

Put this before any other controller:

```txt
app.use(function(req, res, next) {
  if (req.secure) {
    res.setHeader('Strict-Transport-Security', 'max-age=63072000; includeSubDomains') // 2 years
  }
  next()
})
```

Alternatively, use the `helmet` NPM package:

```txt
var helmet = require('helmet')
    ...
    app.use(helmet.hsts({
          maxAge: 31536000000,
          includeSubdomains: true,
          force: true
    }));
```

## Directives

- `max-age`: sets how long browsers apply the HSTS policy (31536000 means one year)
- `includeSubDomains`: applies HSTS to both the domain and its subdomains
- `preload`: allows the site to be added to HSTS preload lists

`max-age` is required. The other directives are optional.

---

- [RFC 6797](https://tools.ietf.org/html/rfc6797)
- Check your HSTS configuration with [HSTS preload](https://hstspreload.org/)
