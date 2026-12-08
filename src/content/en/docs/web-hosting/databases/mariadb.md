---
title: MariaDB / MySQL
eleventyNavigation:
  key: MariaDB / MySQL
  parent: Databases
  order: 1
---

## Supported versions

||
|---|
|10.11|
|11.4|
|11.8|

## Connection

|||
|---|---|
|**Server**|mysql-[account].alwaysdata.net|
|**Port**|3306 (default MySQL port)|
|**Web interface**|[phpMyAdmin](https://phpmyadmin.alwaysdata.com/)|

These login details depend on the account. You can find the exact values in the **Databases > MySQL** section of the
administration interface.

### Example with `mysql`

In this example, you use [SSH access](/en/docs/web-hosting/remote-access/ssh/) with the following information:

- Account name: `[account]`
- Database name: `[account]_base`
- You use the default SSH and database users, that is, the users created when the accounts were opened.

```sh
[account]@ssh:~$ mysql -h mysql-[account].alwaysdata.net -u [account] -p [account]_base
```

## Permissions

When you create your MySQL databases and users, you can grant the following permissions:

- Full access (GRANT ALL PRIVILEGES)
- Read-only (GRANT READONLY)
- No access

> [!CAUTION] Warning
> If you change the permissions of your users with a third-party application, then any validation in the administration
> interface or through the API resets the permissions according to the rules above.

## Restore a database from its daily backup

You have several options:

- Use our [backup restoration](/en/docs/web-hosting/backups/restore-a-site/) feature.
- Use the following command:

    ```sh
    zstdcat /home/[account]/admin/backup/[date]/mysql/[database].sql.zst | mysql -h mysql-[account].alwaysdata.net -u [user] -p [database]
    ```

- Download the archive and use the client of your choice.

> [!TIP] Tip
> Archived content in your *backup* space, such as database dumps, uses the
> [Zstandard](https://github.com/facebook/zstd) format. To handle it, use the
> [official `zstd*` tools](https://github.com/facebook/zstd/releases/latest) or the
> [7-Zip plugin](https://www.tc4shell.com/en/7zip/modern7z/).

## Miscellaneous

On the Public Cloud, the maximum number of simultaneous connections per user is *40*. On the Private Cloud, you can ask
to change it.

An [ANALYZE TABLE](https://mariadb.com/kb/en/analyze-table/) runs daily on all of your tables to keep good performance.
You can also run it yourself when your data changes a lot—for example, after a database import.

To view the MariaDB configuration, use the `show variables` SQL query.

*MySQL events* aren't supported on our Public Cloud.

On the Public Cloud, you can change `sql_mode` per [connection](https://dev.mysql.com/doc/refman/8.0/en/sql-mode.html)
(SET SESSION).

You can add an IP restriction to a MySQL user. Only one IP address or netmask can be allowed, and other connections are
blocked. With a netmask, only IPv4 is supported.

On the Private Cloud, you can still use our [phpMyAdmin](https://phpmyadmin.alwaysdata.com/) after you
[close](/en/docs/technical-specifications/configure-firewall/) the MySQL port.

> [!NOTE]
> [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) users can ask to use MySQL instead.

---

- [MariaDB documentation](https://mariadb.com/kb/en/library/documentation/)
- [MySQL documentation](https://dev.mysql.com/doc/)
