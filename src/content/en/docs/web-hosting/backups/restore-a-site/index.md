---
title: Restore a site
eleventyNavigation:
  key: Restore a site
  parent: Backups
  order: 1
---

The backups of your files and databases are in the `/home/[account]/admin/backup` directory of your account. You can
restore them in the **Advanced > Restore a backup** menu.

1. Select the date that you want.
    ![](images/admin-panel_restoration.png)

2. Select the databases, the directories, or both, that you want to restore[^1].
    ![](images/admin-panel_restoration-site.png)

> [!CAUTION] Warning
> The restoration overwrites the current configuration. Make a backup first.

<!-- -->

> [!NOTE]
> The restoration time depends on the size of the files to restore.

## Restore with SSH

To restore a backup manually, follow these steps:

- Connect to your account [with SSH](/en/docs/web-hosting/remote-access/ssh/).

- Restore files:

    ```sh
    rsync -av --delete /home/[account]/admin/backup/[date]/files/[directory]/ /home/[account]/[directory]/
    ```

> [!CAUTION] Warning
> `--delete` deletes all of the files of this directory that were created after the backup date.
> To run a test, add `-n`.

- Restore a MySQL database:

    ```sh
    zstdcat /home/[account]/admin/backup/[date]/mysql/[database].sql.zst | mysql -h mysql-[account].alwaysdata.net -u [user] -p [database]
    ```

- Restore a PostgreSQL database:

    ```sh
    zstdcat /home/[account]/admin/backup/[date]/postgresql/[database].sql.zst | psql -h postgresql-[account].alwaysdata.net -U [user] -W -d [database]
    ```

> [!TIP] Tip
> Archived content in your *backup* space, such as database dumps, uses the
> [Zstandard](https://github.com/facebook/zstd) format. To handle it, use the
> [official `zstd*` tools](https://github.com/facebook/zstd/releases/latest) or the
> [7-Zip plugin](https://www.tc4shell.com/en/7zip/modern7z/).

[^1]: You don't have to restore both databases and files.
