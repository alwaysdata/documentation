---
title: Use the Static files type
eleventyNavigation:
  key: Static files
  parent: HTTP servers
  order: 2
---

To run a static site, such as an HTML site, or to serve media for a site that uses uWSGI, use the Static files type.

Go to the **Web > Sites > Add a site** menu.
![](images/admin-panel_sites-list.png)

- Name: display name in the administration interface, for information only
- Addresses: the addresses to reach your site (`*.example.org` for _catch-all_ addresses)

![](images/admin-panel_add-site-general.png)

- Type: Static files
- Root directory: the directory that contains your application

![](images/admin-panel_static-files.png)

## Error messages

### 403 Forbidden

By default, the HTTP server looks for a file named `index.html` for the home page. Rename your file, or use the
[DirectoryIndex](https://httpd.apache.org/docs/2.4/mod/mod_dir.html#directoryindex) directive in a `.htaccess` file.
