---
title: Move a website
eleventyNavigation:
  key: Move a website
  parent: Sites
  order: 12
---

This article explains how to move a site to another alwaysdata account.

This procedure uses [SSH access](/en/docs/web-hosting/remote-access/ssh/) rather than FTP, because FTP requires you to
download the files locally and then upload them to the target account.

This example uses the following information:

- Source account name: `foo`
- Target account name: `bar`
- Source database name: `foo_base`
- Target database name: `bar_base`
- Site directory: `$HOME/www/`
- You use the default SSH and database users, that is, the users created when the accounts were opened—for example,
  `foo` for the _foo_ account and `bar` for the _bar_ account.

## 1. Copy the files

Connect with SSH to the **target** account, and then use the [scp](https://linux.die.net/man/1/scp) command:

```sh
bar@ssh:~$ scp -r foo@ssh-foo.alwaysdata.net:/home/foo/www/* ~/www/
```

## 2. Import the database

This step is necessary only if your site connects to a database.

If both accounts use the same DBMS version and belong to the same profile, then you can use our [database
duplication](/en/docs/web-hosting/databases/duplicate-database/) feature.

Otherwise, create the database on the _target_ account, and then run the following commands:

- MySQL:

```sh
bar@ssh:~$ mysqldump -u foo -p -h mysql-foo.alwaysdata.net foo_base > foo_base.sql
bar@ssh:~$ mysql -h mysql-bar.alwaysdata.net -u bar -p bar_base < foo_base.sql
bar@ssh:~$ rm foo_base.sql
```

- PostgreSQL:

```sh
bar@ssh:~$ pg_dump -U foo -W -h postgresql-foo.alwaysdata.net foo_base > foo_base.sql
bar@ssh:~$ psql -h postgresql-bar.alwaysdata.net -U bar -W -d bar_base < foo_base.sql
bar@ssh:~$ rm foo_base.sql
```

> [!NOTE]
> In both cases, edit the configuration file of the copied site so that it points to the newly imported database.

## 3. Move the addresses

> [!NOTE]
> Only the _account owner_ can start the transfer.

Finally, move the addresses of the site and their auto-generated SSL certificate.

1. Go to the **Web > Sites** section of the source account.
2. Choose the **Transfer to another account** action.
![](images/admin-panel_move-website-1.png)
3. Follow the steps.
![](images/admin-panel_move-website-2.png)

**Warning**: for sites that use a command[^1], the port of the transferred site can change.

> [!NOTE]
> You can't transfer a `.alwaysdata.net` address, because it's linked to the account name.

<!-- -->

> [!TIP] Tip
> To move the site to another one of _your_ accounts, enter your own email address.

[^1]: Node.js, User program, Elixir, and Deno sites.
