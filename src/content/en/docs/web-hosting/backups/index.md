---
title: Backups
eleventyNavigation:
  key: Backups
  parent: Web hosting
  order: 7
---

Your files, databases, and emails are backed up **daily**. The backups are available in the
`/home/[account]/admin/backup` directory of your account. They're kept for a *rolling* number of days, which depends on
your plan:

| Public Cloud | | | | | Private Cloud | |
| --- | --- | --- | --- | --- | --- | --- |
| Free | Small | Medium | Large | X-Large | Dedicated servers | Gold servers |
| 3 days | 7 days | 20 days | 20 days | 30 days | 30 days | 30 days |

Whatever your plan, the backups are stored in a *dedicated data center*, several kilometers away from the production
center and run by another provider.

You can restore [a site](/en/docs/web-hosting/backups/restore-a-site/) or
[emails](/en/docs/web-hosting/backups/restore-emails/) in the **Advanced > Restore a backup** tab of the administration
interface.

> [!NOTE]
> Backups don't count toward the disk space quota of an account.

<!-- -->

> [!TIP] Tip
> Archived content in your *backup* space, such as database dumps, uses the
> [Zstandard](https://github.com/facebook/zstd) format. To handle it, use the
> [official `zstd*` tools](https://github.com/facebook/zstd/releases/latest) or the
> [7-Zip plugin](https://www.tc4shell.com/en/7zip/modern7z/).

## How backups work

- Backups run at night (Paris time zone).
- Files and emails are backed up with `rsync`, non-atomically: a file modified during the backup can be inconsistent
  with the other files.
- Databases are backed up with `mysqldump` (MariaDB) and `pg_dump` (PostgreSQL).
- Backup uploads and downloads are encrypted (TLS).
- Backups are read-only.

---

- [alwaysdata business continuity plan](/en/docs/technical-specifications/drp/)
