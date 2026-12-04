---
title: Fix "Connection to upstream refused/skipped" errors
eleventyNavigation:
  key: Upstream errors
  parent: Site troubleshooting
  order: 1
---

The **Connection to upstream refused** and **Connection to upstream skipped** errors indicate a problem when the
application starts. Either the _HTTP server_ fails to start, or the _application_ starts but doesn't listen on the
correct IP. In both cases, you can find more information in the `/home/[account]/admin/logs/sites` logs.

The following examples are a partial list:

## Apache

### Disk quota exceeded

```log
=> Sites log for a site that uses Apache:
STDERR: (122)Disk quota exceeded: apache: could not open error log file /home/foo/admin/logs/apache/apache.log.

=> Apache logs (/home/[account]/admin/logs/apache):
[error] (122)Disk quota exceeded: Couldn't bind unix domain socket /home/foo/admin/config/apache/run/cgisoc
k.XXXXXXX
[error] (122)Disk quota exceeded: could not create /home/foo/admin/config/apache/run/apache.pid
[error] apache: could not log pid to file /home/foo/admin/config/apache/run/apache.pid
```

Upgrade to the next pack in the **Subscriptions** tab of the administration interface, or delete files.

### Apache log not found

```log
STDERR: (2)No such file or directory: apache: could not open error log file /home/foo/admin/logs/apache/apache.log.
STDERR: Unable to open logs
```

To regenerate the log, restart the Apache instance (**Web > Sites > Restart** a PHP site). Alternatively, make a
significant change to one of the sites involved—for example, add a dummy address.

### Unwanted characters

```log
STDERR: Syntax error on line XXX of /home/foo/admin/config/apache/sites.conf:
STDERR: Invalid command 'XXX', perhaps misspelled or defined by a module not included in the server configuration
```

Unwanted characters or directives with incorrect syntax were added in one of the following places: the **Global
directives** field of a **Custom Apache** site, the **virtual host** field of the site involved, or the Apache
configuration (**Web > Configuration > Apache**). Fix or delete them.

> [!NOTE]
> There is only one Apache server for each account. So, when possible, manage [Apache
> directives](https://httpd.apache.org/docs/) at the virtual host level or in an `.htaccess` file.

## uWSGI

```log
=> Sites logs:
STDERR: [uWSGI] getting INI configuration from /home/foo/admin/config/uwsgi/XXXXX.conf
Upstream starting failed: /usr/alwaysdata/uwsgi/2.0.17.1/bin/uwsgi --ini /home/foo/admin/config/uwsgi/XXXXX.conf (return code: 1 | reason: -)

=> uWSGI logs (/home/[account]/admin/logs/uwsgi):
chdir() to /home/foowww
chdir(): No such file or directory [core/uwsgi.c line 2631]
-----
failed to open python file /home/foo/www/app.py
unable to load app 0 (mountpoint='') (callable not found or import error)
-----
unable to find "application" callable in file /home/foo/www/manage.py
-----
ModuleNotFoundError: No module named 'XXXX'
```

Depending on the error, fix the site, the virtual environment, or the script itself.

For example, for a Python application such as Django, check that the version in the virtual environment matches the
version set for the site in the administration interface.

## Other HTTP servers

For sites that don't use Apache or uWSGI, use [SSH](/en/docs/web-hosting/remote-access/ssh/) to check that the program
starts. In particular, check that it listens:

- on IPv6
- on the given IP and port

### Upstream not ready

```log
Upstream starting failed: node ~/www/app.js (return code: - | reason: No such file or directory: '/www/')
```

The working directory set in **Web > Sites** doesn't exist.

### Incorrect command (path)

```log
STDERR: internal/modules/cjs/loader.js:589
STDERR:     throw err;
STDERR:     ^
STDERR:
STDERR: Error: Cannot find module '/home/foo/www/app.js'
STDERR:     at Function.Module._resolveFilename (internal/modules/cjs/loader.js:587:15)
STDERR:     at Function.Module._load (internal/modules/cjs/loader.js:513:25)
STDERR:     at Function.Module.runMain (internal/modules/cjs/loader.js:760:12)
STDERR:     at startup (internal/bootstrap/node.js:308:19)
STDERR:     at bootstrapNodeJSCore (internal/bootstrap/node.js:878:3)
Upstream starting failed: node ~/www/app.js
```

The _/home/foo/www/app.js_ file doesn't exist.

## Cannot parse upstream response

This error means that an HTTP response returned by your server or application is invalid (malformed). So, our proxy
can't parse it or return it.
