---
title: Restore emails
eleventyNavigation:
  key: Restore emails
  parent: Backups
  order: 2
---

The backups of your emails are in the `/home/[account]/admin/backup` directory of your account. You can restore them in
the **Advanced > Restore a backup** menu.

> [!NOTE]
> The restoration puts back the emails as they were on the backup date. It doesn't delete any email received or sent
> after that date.

1. Select the date that you want.
    ![](images/admin-panel_restoration.png)

2. Select the mailboxes.
    ![](images/admin-panel_restoration-emails.png)

> [!NOTE]
> The restoration time depends on the size of the files to restore.

## Restore with SSH

To restore a backup manually, follow these steps:

- Connect to your account [with SSH](/en/docs/web-hosting/remote-access/ssh/).

- Restore emails:

    ```sh
    rsync -av /home/[account]/admin/backup/[date]/mails/[domain]/[mailbox]/ /home/[account]/admin/mail/[domain]/[mailbox]/
    ```
