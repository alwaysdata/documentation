---
title: "Admin directory: Overview"
eleventyNavigation:
  key: "Admin directory: Overview"
  parent: Remote access
  order: 5
---

Every account contains a `/home/[account]/admin` directory at its root. You can access it with
[FTP](/en/docs/web-hosting/remote-access/ftp/), [SSH](/en/docs/web-hosting/remote-access/ssh/),
[SFTP](/en/docs/web-hosting/remote-access/sftp/), or [WebDAV](/en/docs/web-hosting/remote-access/webdav/).

This directory contains the following items:

- _mail_: [NFS](https://en.wikipedia.org/wiki/Network_File_System) mount (Public Cloud) or symbolic link (Private
  Cloud) of the [emails](/en/docs/emails/)
- _config_
- _data_: stores [WebDAV](/en/docs/web-hosting/remote-access/webdav/) configuration files
- _logs_
- _tmp_: stores the temporary files of your applications (replaces /tmp)
- _backup_: NFS mount of the [backups](/en/docs/web-hosting/backups/), which are NOT stored locally

> [!NOTE]
> This directory is NOT meant to store your files.

## config

This directory hosts the configuration files of Apache, uWSGI, and languages. You have **read-only** access to it. You
make changes directly in the administration interface, in the **Environment**, **Web > Configuration**, or **Web >
Sites** tabs.

## logs

This directory collects several types of logs:

- _http_: access to your [sites](/en/docs/web-hosting/sites/)
- _sites_: starts, stops, and failures of the "upstream" web servers
- _jobs_: runs of your [scheduled tasks](/en/docs/web-hosting/tasks/)
- _services_: runs of your [services](/en/docs/web-hosting/services/)
- _apache_: one log for all of the applications that use this web server (PHP and Custom Apache)
- _php_: one log for all of the applications that use the PHP programming language
- _uwsgi_: one log for each application (Python WSGI, Ruby Rack, and Ruby on Rails <= 2.x)

The administration interface shows an excerpt of these logs (**Logs** - 📄).

> [!NOTE]
> By default, these logs are kept as long as the account exists. You can set a log **retention period** for each
> account in the **Advanced > Logs** menu. On the Private Cloud, you can also set it at the server level, in the
> **HTTP** menu of the server.
> _After the retention period ends, all logs (http, sites, jobs, and others) are deleted._

Only the _apache_, _php_, and _uwsgi_ logs of the current month count toward the disk space quota of an account.
