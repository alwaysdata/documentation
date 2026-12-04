---
title: Create an email address
eleventyNavigation:
  key: Create an email address
  parent: Emails
  order: 1
---

In the **Emails > Addresses** section of the administration interface, you can create mailboxes. You must first add a
[domain name](/en/docs/domains/).

![](images/admin-panel_mailbox-list.png)

- To create several mailboxes at the same time, [use a CSV file](/en/docs/emails/create-an-email-address/create-mailboxes-using-csv/).

- You can also [migrate your email addresses from another hosting provider](/en/docs/emails/create-an-email-address/transfer-in/).

The form contains the following fields.

## Required information

![](images/admin-panel_create-mailbox_required-infos.png)

- _Domain_: the domain name of the address to create.
- _Local part_: the part of the email address to the left of the _@_. For example, to create `contact@example.org`,
  the local part is `contact`. You can also create a [catch-all
  address](/en/docs/emails/create-an-email-address/catch-all/).
- _Password_: the password required to log in to this email address.

## Antispam

The antispam that filters unwanted advertising emails (_spam_) is the free software [Rspamd](https://rspamd.com/).

> [!CAUTION] Caution
> The antispam that you configure applies to incoming emails. Emails sent from our servers always go through an antispam
> that you can't configure.

![](images/admin-panel_mailbox_antispam.png)

- _Score_: the antispam gives each message a score based on the probability that the message is spam. Messages above
  this score are stored in a folder. The lower the score, the more likely an email is to be marked as spam. Keep the
  default value.
- _Spam folder_: the folder where spam is moved. The default folder is `Spam`.
- _Spam score for deletion_: messages above this score are deleted directly. They aren't stored in the spam folder.
  Unless you know what you're doing, keep the default value.

The [ClamAV](http://www.clamav.net/) antivirus is included in Rspamd to filter emails that might be infected.

## Folder purge

![](images/admin-panel_mailbox_purge.png)

- _Retention period_: after this period, messages are permanently deleted.
- _Folders to purge_: a list of folders to purge, separated by spaces.

> [!NOTE]
> This feature is useful when you use the antispam or the antivirus: you must empty their folders regularly.

## Redirection

![](images/admin-panel_mailbox_redirection.png)

- _Addresses_: the addresses that emails are redirected to, separated by spaces.
- _Keep a local copy_: if you select this checkbox, all of the redirected emails are also copied to this mailbox.
  Otherwise, emails are only redirected, not stored.
  - If you clear this checkbox, the address is an [alias](https://en.wikipedia.org/wiki/Email_alias).

> [!NOTE]
> If you use the antivirus or the antispam, emails that are considered fraudulent are never redirected. This prevents
> relaying these messages to external providers.

<!-- -->

> [!CAUTION] Caution
> The authentication rules (SPF, DKIM, DMARC) of senders don't necessarily allow the alwaysdata email servers. This can
> block redirections.

## Autoresponder

![](images/admin-panel_mailbox_responder.png)

- _Repeat frequency_: the autoresponder sends only one message per address during this period, in days.
- _Subject_: the subject of the automatic message.
- _Message_: the body of the automatic message.

## Quota

![](images/admin-panel_mailbox_quota.png)

- _Size_: the maximum size of the mailbox, in MB. If the mailbox reaches this quota, new messages are rejected.

> [!NOTE]
> If you don't set a maximum size, the available space of the plan is the limit.

## Sieve script

![](images/admin-panel_mailbox_sieve.png)

Sieve lets you run [more specific operations](/en/docs/emails/incoming-emails/use-sieve-scripts/) when you receive
messages. If you enable the Sieve script, it runs after all of the operations configured in the mailbox form.
