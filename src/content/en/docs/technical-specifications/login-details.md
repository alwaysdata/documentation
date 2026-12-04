---
title: Login details
eleventyNavigation:
  key: Login details
  parent: Technical specifications
  order: 1
---

The subdomain that you get when you create your account ends with **.net**, not _.com_ like other alwaysdata domains.

> Replace [account] as needed.

|Feature|Details|
|---|---|
|**Administration**||
|URL|<https://admin.alwaysdata.com>|
||Email and password, [two-factor authentication available](/en/docs/admin-billing/profile/two-factor-authentication/)|
|API|[api.alwaysdata.com/v1](/en/docs/development/api/) (subject to a _[rate limit](/en/docs/development/api/usage/#rate-limit)_)|
||[Tokens](/en/docs/admin-billing/profile/tokens/) available in _Profile_|
|**Generic**||
|DNS|Primary: dns1.alwaysdata.com|
||Secondary: dns2.alwaysdata.com|
|MX|Primary: mx1.alwaysdata.com (TTL: 10)|
||Secondary: mx2.alwaysdata.com (TTL: 20)|
||With [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/): [server].alwaysdata.net (TTL: 5)|
|**Databases**||
|MySQL|Host: mysql-[account].alwaysdata.net|
||Port: 3306|
||Administration interface: [phpMyAdmin](https://phpmyadmin.alwaysdata.com)|
|PostgreSQL|Host: postgresql-[account].alwaysdata.net|
||Port: 5432|
||Administration interface: [phpPgAdmin](https://phppgadmin.alwaysdata.com)|
|RabbitMQ|Host: rabbitmq-[account].alwaysdata.net|
||Port: 5672|
|Redis|Host: localhost or 127.0.0.1|
||Port: 6380|
|Memcached|Host: localhost or 127.0.0.1|
||Port: 11211|
|**Emails**||
|Webmail|[Roundcube](https://webmail.alwaysdata.com)|
|Mailing lists|[Mailman](https://mailman.alwaysdata.com)|
|IMAP|Host: imap-[account].alwaysdata.net|
||Ports: 993 (SSL/TLS)|
|POP3|Host: pop-[account].alwaysdata.net|
||Ports: 995 (SSL/TLS)|
|SMTP|Host: smtp-[account].alwaysdata.net|
||Ports: 465 (SSL/TLS)|
||Authentication: required (email address and its password)|
|CardDAV|Host: carddav-[account].alwaysdata.net|
|CalDAV|Host: caldav-[account].alwaysdata.net|
|**Remote access**||
|FTP|Host: ftp-[account].alwaysdata.net|
||Port: 990 (SSL/TLS)|
|SFTP|Host: ssh-[account].alwaysdata.net|
||Port: 22|
|SSH|Host: ssh-[account].alwaysdata.net|
||Port: 22|
||Web access (with Shell In A Box): `https://ssh-[account].alwaysdata.net`|
|WebDAV|Host: webdav-[account].alwaysdata.net|
||Port: 80|
|**Services**||
||Host: services-[account].alwaysdata.net|
||Ports: from 8300 to 8499|

> [!NOTE]
> The default login is the **account name**, except for emails, where the login is the email address. The password is
> the one that you set when you created the account. All passwords are encrypted, so we can't retrieve them, but you
> can change them in the dedicated menus.
