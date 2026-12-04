---
title: Redirect HTTP addresses
eleventyNavigation:
  key: Address redirection
  parent: HTTP servers
  order: 1
---

Go to the **Web > Sites > Add a site** menu.

![](images/admin-panel_sites-list.png)

- Name: display name in the administration interface, for information only
- Addresses: the addresses to reach your site (`*.example.org` for _catch-all_ addresses)

![](images/admin-panel_add-site-general.png)

- Type: Redirection
- Destination URL: the address to redirect to
- Redirection type:
  - Permanent (HTTP code `301`): for standard use, to redirect a visitor from address A to address B. Search engines
    update their index with the new destination page.
  - Temporary (HTTP code `302`): usually used during site maintenance. Search engines keep the original page in their
    index.
- Add the request path to the destination URL

![](images/admin-panel_redirect.png)

## Redirect with Apache

For sites of the PHP, Static files, and Custom Apache types, you can also use a `.htaccess` file and the
[Redirect](https://httpd.apache.org/docs/2.4/mod/mod_alias.html#redirect) directive.

## Redirect with uWSGI

For sites of the Python WSGI, Ruby Rack, and Ruby on Rails <= 2.x types, you can also use the
[InternalRouting](https://uwsgi-docs.readthedocs.io/en/latest/InternalRouting.html) method and its `router-redirect`
plugin in the advanced configuration of the site.
