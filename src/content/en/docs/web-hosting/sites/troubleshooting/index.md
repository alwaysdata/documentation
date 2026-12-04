---
title: Troubleshooting
eleventyNavigation:
  key: Site troubleshooting
  parent: Sites
  order: 99
---

- [Clean up an infected website](/en/docs/web-hosting/sites/troubleshooting/clean-up-a-site/)
- [PHP](/en/docs/web-hosting/languages/php/troubleshooting/)

## Connection

External services that check whether a site is available: [Where's It Up?](https://wheresitup.com/),
[Screenshot Guru](https://screenshot.guru/) (with a screenshot).

- [Connection to upstream refused, Connection to upstream skipped, Upstream not ready, Cannot parse upstream response](/en/docs/web-hosting/sites/troubleshooting/connection-to-upstream/)

### This site can't be reached / server DNS address could not be found

- Use `whois`[^1] to check that the domain exists, isn't expired, and isn't blocked by
  [ICANN](https://www.icann.org/).
- Check the [DNS resolution](https://www.dnswatch.info/) of the address.

Adding the domain in **Domains** isn't enough to create a website. You must also add the addresses in **Web > Sites**.

### 403 Forbidden

For sites that use [Apache](/en/docs/web-hosting/sites/http-servers/configure-apache/), Apache looks by default for a
home page file named `index.html` or `index.php`. Rename your file, or use the
[DirectoryIndex](https://httpd.apache.org/docs/2.4/mod/mod_dir.html#directoryindex) directive in an `.htaccess` file.

### 500 errors

The web server (for example, Apache), the language, or the application itself can return these errors. To get more
information for a fix, set up debug logs.

### Blank page

A blank page without a message or error code usually means an application problem: the code in the HTTP logs is *200*,
which shows that the request reaches the application. To get more information for a fix, set up debug logs.

## Apache logs

The logs are in the `/home/[account]/logs/apache` directory.

### Broken pipe / Connection reset by peer

```txt
Broken pipe: [client X.X.X.X:0] mod_fcgid: ap_pass_brigade failed in handle_request_ipc function
(104)Connection reset by peer: [client X.X.X.X:0] mod_fcgid: ap_pass_brigade failed in handle_request_ipc function
```

The client closed the connection—for example, because the visitor closed their tab before the page fully loaded.
**This is normal.**

### Premature end of script headers

```txt
Premature end of script headers: index.php, referer: https://example.org
```

The *server* stopped suddenly, and Apache returns a 500 error. **This must not happen in normal conditions.** It can
have many causes: a PHP bug, an application bug, a PHP process killed by the kernel, and others.

To find the cause, analyze all of the logs available to you: application logs, PHP logs, and others.

[^1]: For more information, see [whois](https://en.wikipedia.org/wiki/WHOIS).
