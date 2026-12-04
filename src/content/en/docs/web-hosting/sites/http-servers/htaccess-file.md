---
title: .htaccess file
eleventyNavigation:
  key: .htaccess file
  parent: HTTP servers
  order: 99
---

`.htaccess` files are Apache configuration files. This page shows some of their most common uses.

## Protect a directory with a password

Restrict access to files to some users with a username and a password.

```apache
AuthName "Protected access"
AuthType Basic
AuthUserFile /home/[account]/path/to/.htpasswd
Require valid-user
```

The `.htpasswd` file contains the list of allowed username and password pairs. You can place it anywhere, but it must
not be readable from outside.

To create the `.htpasswd` file, run the following command:

```sh
htpasswd -c .htpasswd <user>
```

Replace `<user>` with the username that you want. The tool asks you to enter the matching password twice.

## Restrict access to a directory

Block access to a directory for a domain or an IP address. Conversely, you can allow access to the directory only for
the IP addresses or domains that you want.

```apache
order deny,allow
deny from all
allow from <IP address / domain>
require user <user login>
```

## Customize error messages (403, 404, and others)

The following syntax sets custom error pages:

```apache
ErrorDocument 403 /errors/403.php
ErrorDocument 404 /errors/404.php
```

This syntax works for any [HTTP response code](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes).

## Redirect

To redirect, you can declare a site of the [Redirection](/en/docs/web-hosting/sites/http-servers/redirect/) type. You
can also use the `.htaccess` file:

```apache
Redirect 301 <source file> <destination file>
```

You can also redirect a whole directory this way:

```apache
RedirectMatch 301 <source directory>(.*) <destination directory>/$1
```

## Rewrite URLs

*URL rewriting* changes the structure of links. It often improves the indexing of your pages, and so the search
ranking of your site, because it adds keywords to the addresses.

```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^(.*)$ {source file}/$1
```

## Possible errors

Any error related to `.htaccess` appears in the **`/home/[account]/admin/logs/apache/apache.log`** file.

```log
Invalid command '\xef\xbb\xbf', perhaps misspelled or defined by a module not included in the server configuration
```

The `.htaccess` file wasn't saved in the right format. Save your file without a
[byte order mark (BOM)](https://en.wikipedia.org/wiki/Byte_order_mark). This is usually an option of your editor.
