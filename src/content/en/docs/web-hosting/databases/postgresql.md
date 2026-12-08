---
title: PostgreSQL
eleventyNavigation:
  key: PostgreSQL
  parent: Databases
  order: 2
---

## Supported versions

| |
| --- |
| 16 |
| 17 |
| 18 |

## Connection

| | |
| --- | --- |
| **Server** | postgresql-[account].alwaysdata.net |
| **Port** | 5432 (default PostgreSQL port) |
| **Web interface** | [phpPgAdmin](https://phppgadmin.alwaysdata.com/) |

These login details depend on the account. You can find the exact values in the **Databases > PostgreSQL** section of
the administration interface.

A *pgBouncer* runs on port `5433`. You can connect to it instead of connecting to PostgreSQL directly.

### Example with `psql`

In this example, you use [SSH access](/en/docs/web-hosting/remote-access/ssh/) with the following information:

- Account name: `[account]`
- Database name: `[account]_base`
- You use the default SSH and database users, that is, the users created when the accounts were opened.

```sh
[account]@ssh:~$ psql -h postgresql-[account].alwaysdata.net -U [account] -W -d [account]_base
```

## Permissions

When you create your PostgreSQL databases and users, you define the permissions that you want, and then our system runs
the following operations:

- REVOKE ALL PRIVILEGES on the database and its schemas
- If your user must have **full access**:
  - GRANT ALL PRIVILEGES on the database and its schemas
  - ALTER DEFAULT PRIVILEGES: GRANT ALL PRIVILEGES on TABLES, SEQUENCES, and FUNCTIONS
  - GRANT ALL PRIVILEGES on TABLES, SEQUENCES, and FUNCTIONS
- If your user must have **read-only** access:
  - GRANT CONNECT on the database
  - GRANT USAGE on the schemas
  - ALTER DEFAULT PRIVILEGES:
    - GRANT SELECT on TABLES and SEQUENCES
    - GRANT EXECUTE on FUNCTIONS
  - GRANT SELECT on TABLES and SEQUENCES
  - GRANT EXECUTE on FUNCTIONS

> [!CAUTION] Warning
> If you change the permissions of your users with a third-party application, then any validation in the administration
> interface or through the API resets the permissions according to the rules above.

## Options

When you create a database, the following options are available:

- **Locale**: sets the encoding, `LC_COLLATE`, and `LC_CTYPE`.
- **Extensions**: you can enable PostgreSQL extensions in one click—for example, `hstore`, `pgcrypto`, or `PostGIS`. If
  you need an extension that isn't listed, contact [support](https://admin.alwaysdata.com/support/add/).
  - [Support](https://admin.alwaysdata.com/support/add/) enables `plperl` on request.
  - [Support](https://admin.alwaysdata.com/support/add/) enables `pgrouting` and `postgis_raster` on request for
    databases on PostgreSQL 13 or later.

## Restore a database from its daily backup

You have several options:

- Use our [backup restoration](/en/docs/web-hosting/backups/restore-a-site/) feature.
- Use the following command:

    ```sh
    zstdcat /home/[account]/admin/backup/[date]/postgresql/[database].sql.zst | psql -h postgresql-[account].alwaysdata.net -U [user] -W -d [database]
    ```

- Download the archive and use the client of your choice.

> [!TIP] Tip
> Archived content in your *backup* space, such as database dumps, uses the
> [Zstandard](https://github.com/facebook/zstd) format. To handle it, use the
> [official `zstd*` tools](https://github.com/facebook/zstd/releases/latest) or the
> [7-Zip plugin](https://www.tc4shell.com/en/7zip/modern7z/).

## Miscellaneous

On the Public Cloud, the maximum number of simultaneous connections per user is *50*. On the
[Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/), you can ask to change it.

All users can see the names of all databases and users on the PostgreSQL servers. This is a limitation of PostgreSQL in
a shared environment. The content of the databases is **not** accessible.

*Untrusted* PostgreSQL languages can't be used on our servers. These languages can run arbitrary code with the
permissions of the administrator user that runs PostgreSQL.

On the Private Cloud, you can still use our [phpPgAdmin](https://phppgadmin.alwaysdata.com/) after you
[close](/en/docs/technical-specifications/configure-firewall/) the PostgreSQL port.

---

- [PostgreSQL documentation](https://www.postgresql.org/docs/)
