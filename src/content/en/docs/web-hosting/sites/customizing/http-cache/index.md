---
title: HTTP cache
eleventyNavigation:
  key: HTTP cache
  parent: Customization
  order: 5
---

The HTTP cache temporarily stores web documents—for example, HTML pages, CSS documents, and images. The cache reduces
the latency of the server when it serves a page, its workload, or both.

- [Enable the HTTP cache on WordPress](/en/docs/web-hosting/sites/customizing/activate-http-cache-on-wordpress/)

## Concept

When a user requests a page, the matching web server generates the page and sends it over the network. The cache
intercepts the response and stores it in its local memory before it serves the response to the user.

![Caching a resource when it is requested](images/http-cache_part-1.png)

When the same user or another user sends a request for the same page, the cache returns the page because it holds a
copy of the requested resource. The web server isn't queried.

![Returning a resource cached previously](images/http-cache_part-2.png)

The specifications of the standard are in [RFC 7234](https://tools.ietf.org/html/rfc7234).

## Use the HTTP cache

### 1. Check that your application supports the cache

To let the cache ask the upstream whether the requested resource changed, the application **must** provide the `Etag`
header, the `Last-Modified` header, or both.

A response **can't** be cached if any of the following conditions is true:

- The **`Vary`** header is `*`.
- The **`Content-Type`** header is missing.
- The **`Content-Type`** header isn't one of the following values: `text/html`, `text/xml`, `text/plain`,
  `application/xml`, `application/html+xml`, `application/rss+xml`, `application/rdf+xml`, `application/atom+xml`,
  `text/css`, `text/javascript`.
- The **`Cache-Control`** header is one of the following values: `private`, `no-store`, `no-cache`, `no-transform`.
- The **`Set-Cookie`** header is present.
- The **`Authorization`** header exists, but **`Cache-Control`** has none of the following values: `public`,
  `must-revalidate`, `proxy-revalidate`, `s-maxage`.
- The **_HTTP status code_** isn't one of the following: 200, 203, 204, 206, 300, 301, 404, 405, 410, 414, 501.

### 2. Enable the HTTP cache

Go to **Web > Sites > Edit the [site] - ⚙️ > Cache**.

![](images/admin-panel_add-site-cache.png)

### Use `PURGE`

At alwaysdata, you can run `PURGE` in three ways:

1. Use the full URL of the resource—for example, `https://test.alwaysdata.net/foo/bar`. This removes the matching cache
   entry and its variations, which the `Vary` header generates.
2. Add the `X-Cache-Purge-Match: wildcard` header and a wildcard to your URL—for example,
   `https://test.alwaysdata.net/*`. This removes all of the entries that match the URL pattern.
3. Add the `X-Cache-Purge-Match: startswith` header and a partial path to your URL—for example,
   `https://test.alwaysdata.net/foo`. This removes all of the entries that match the URL pattern, including
   `https://test.alwaysdata.net/foo/bar`.

> [!NOTE]
> The HTTP cache fits most cases, but you can also [run
> Varnish](/en/docs/web-hosting/sites/http-servers/user-program/) on your alwaysdata account.

<!-- -->

> Icons: The Noun Project
