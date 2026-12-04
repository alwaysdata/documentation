---
title: Clean up an infected website
eleventyNavigation:
  key: Clean up an infected website
  parent: Site troubleshooting
  order: 2
---

An infected site can show the infection in different ways:

- Sending spam
- Malware that attacks other servers
- Phishing
- Redirection to a third-party site

When alwaysdata support detects an infection, support blocks the malware and contacts the user so that they can fix
the problem.

Automated scripts perform most attacks. So, we don't recommend that you reinstall the site and its extensions in the
same state: the site can be infected again within hours. Take the following actions instead.

## 1. Delete the infected files

Run the following commands, shown for a site that uses PHP, over [SSH](/en/docs/web-hosting/remote-access/ssh/) in
the directory of your site.

- Check the content of your `.htaccess` files to make sure that nobody added redirections or other directives without
  your knowledge. Normally, there is only one `.htaccess` file, at the root of your site:

    ```sh
    find . -type f -name .htaccess
    ```

- Search your files for [malware](https://en.wikipedia.org/wiki/Malware):

    ```sh
    find . -type f -name "*.php" | xargs grep base64_decode
    ```

    ```sh
    find . -name "*.php" | xargs grep eval
    ```

The infection looks like an alphanumeric string that the PHP [eval](https://www.php.net/manual/en/function.eval.php)
function runs:

```php
eval(gzinflate(base64_decode("FZy3sqMKFkX/ZaL3igDvaiI8QngPyRTee8/Xj24n3UFfCcE5e6+li1ScSf9P9TZj2Sd78U+abAWB/S8vsikv/vmPGL9ie7zfvQtBPE2Nzt4HaPd3Q0M1RB6eMYgHwFxCOF+T7/ppow3C7Tl5m9bcQWIs4uYlcw4Envy7f1QeBO4UpzkUACLAO8UvWkhraTtMMWF5rcCGA10u37A0klvx9GzqtUvc2arSuDhOsuvsRdbfTEW1C2IEAhBYr5uEHE/e4voIvKAhvBQJVQg0FD6i6KITcQ97cKjF7dSikH5jVZkgtqk/WoMZgF7NJmjon4izeYBw1d9Ll3Avr5O3g3LzoM192DV8f0tn/FJGIyGRo92...")));
```

This base64-encoded string is a PHP script that runs when the page is called. To understand what the attacker is
trying to do, decode the string:

```php
echo gzinflate(base64_decode("FZy3sqMKFkX/ZaL3igDvaiI8QngPyRTee8/Xj24n3UFfCcE5e6..."));
```

Alternatively:

```sh
find . -name "*.php" -print0 | xargs -0 grep eval
```

```php
$sF="PCT4BA6ODSE_";$s21=strtolower($sF[4].$sF[5].$sF[9].$sF[10].$sF[6]...
```

```php
$qV="stop_";$s20=strtoupper($qV[4].$qV[3]...
```

**Delete** all of these files.

- Inspect your sources for hidden directories that contain a copy of the malware that you deleted:

    ```sh
    find . -type d -name ".*"
    ```

- List the files modified in the last 24 hours (1 is the number of days):

    ```sh
    find . -type f -mtime -1 -print
    ```

- Check the integrity of your database: go through the latest records.

## 2. Find the vulnerability

The creation date, the name, and the calls of the files can help you find the vulnerable URL that the attacker called.
To do so, go through the POST requests in your Apache logs, in the `/home/[account]/admin/logs/http` directory:

```sh
grep POST /home/[account]/admin/logs/http/[year]/http-[date].log[.gz]
```

Examples of suspicious calls:

```log
domain.tld 37.139.47.91 - - [23/Nov/2013:09:13:37 +0100] "POST /wp-content/themes/twentythirteen/404.php?pwd HTTP/1.0" 200 4598 "-" "Mozilla/5.0
domain.tld 81.27.32.147 - - [23/Nov/2013:03:19:16 +0100] "POST //wp-content/themes/lightspeed/framework/_scripts/valums_uploader/php.php HTTP/1.1" 200 100 "-" "-"
domain.tld 31.184.244.18 - - [31/May/2013:02:12:37 +0200] "POST /templates/beez/7c31.php HTTP/1.1" 200 - "-" "-"
```

File names and POST calls to URLs that don't process data are clues. They help you trace back to the first HTTP
request, which is the origin of the infection.

> [!TIP] Tip
> If the infection is **recent** and hard to trace, then you can restore a [backup](/en/docs/web-hosting/backups/).

## 3. Remove the infection vectors

- **Update** the application, its plugins, and its themes **regularly**.
- Delete all inactive plugins and themes.
- Before you install applications or plugins, read their bug reports and security vulnerability reports.
- Set up the [web application firewall](/en/docs/web-hosting/sites/customizing/waf/).
- Change the table name prefix of your database—for example, _wp\__ for WordPress.
- Delete the readme.txt file at the root of your application.
- Delete the users created by default.
- To protect your site from [hotlinking](https://en.wikipedia.org/wiki/Inline_linking), add the following to the
  .htaccess file:

    ```apache
    # Enable the rewrite engine
    RewriteEngine on
    RewriteCond %{HTTP_REFERER} !^$

    # Allow requests from your domain
    RewriteCond %{HTTP_REFERER} !^http(s)?://(www\.)?yourdomain.com [NC]

    # Allow search engines to use the content
    RewriteCond %{HTTP_REFERER}  !search\?q=cache               [NC]
    RewriteCond %{HTTP_REFERER}  !google\.                      [NC]

    # Return an alternative image when others misuse yours
    RewriteRule \.(gif|jpg|png)$ http://domain.tld/hotlink.jpg  [R,NC,L]
    ```

- Add other filtering rules against XSS, HTTP redirections, and PHP variable changes:

    ```apache
    RewriteEngine On
    RewriteCond %{REQUEST_METHOD} (GET|POST) [NC]
    RewriteCond %{QUERY_STRING} ^(.*)(%3C|<)/?script(.*)$ [NC,OR]
    RewriteCond %{QUERY_STRING} ^(.*)(%3D|=)?javascript(%3A|:)(.*)$ [NC,OR]
    RewriteCond %{QUERY_STRING} ^(.*)document\.location\.href(.*)$ [OR]
    RewriteCond %{QUERY_STRING} ^(.*)base64_encode(.*)$ [OR]
    RewriteCond %{QUERY_STRING} ^(.*)GLOBALS(=|[|%[0-9A-Z]{0,2})(.*)$ [OR]
    RewriteCond %{QUERY_STRING} ^(.*)_REQUEST(=|[|%[0-9A-Z]{0,2})(.*)$ [OR]
    RewriteRule (.*) - [F]
    ```

---

## Links

- [Sucuri](http://sucuri.net/): scans your site and identifies possible vulnerabilities
- [Google Webmaster Tools](https://www.google.com/webmasters/tools/home): provides detailed reports on the visibility
  of your site
