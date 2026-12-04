---
layout: layouts/indexed.njk
title: Emails
eleventyNavigation:
  key: Emails
  order: 2
---

We provide SMTP, IMAP, and POP3 access. The server addresses are listed in the **Emails > Addresses** menu. To send
emails, you *must* authenticate with an email address, unless you send them directly from our servers—for example, from
an HTTP application.

Our email servers are standard: we use [Exim](https://www.exim.org/) and [Dovecot](https://www.dovecot.org/).

You can [create an email address](/en/docs/emails/create-an-email-address/) in the **Emails > Addresses** tab of the
administration interface. You can then [read your emails](/en/docs/emails/use-an-email-address/) with the email client
of your choice or with our [webmail](https://webmail.alwaysdata.com).

After you create the email address, you can send emails through our SMTP servers. To receive emails, the domain needs
[MX DNS records](https://en.wikipedia.org/wiki/MX_record). To use our email servers, enter `mx1.alwaysdata.com` and
`mx2.alwaysdata.com`.

- [API resource](https://api.alwaysdata.com/v1/mailbox/doc/)
- [Restore emails](/en/docs/web-hosting/backups/restore-emails/)
- [Use external MX](/en/docs/domains/dns-management/use-external-mx/)
