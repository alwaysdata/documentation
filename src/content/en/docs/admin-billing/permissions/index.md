---
title: Permissions
eleventyNavigation:
  key: Permissions
  parent: Customer area
  order: 4
---

Hosting your data often involves different people. So our administration interface lets you grant permissions at
different levels of granularity.

To set permissions, use the **Permissions** menu of your customer area.

![](images/menu.png)

## Global permissions

- **Account management**: delegates the opening of accounts to your associates (_Subscriptions_ menu);
- **[Billing](/en/docs/admin-billing/billing/)**: lets accounting or administrative departments pay invoices and buy,
  renew, or transfer domains (_Billing_ menu). They also receive an alert when the balance of your account is negative
  or when our teams open a ticket about billing;
- **Technical access to accounts**: lets technical teams manage the technical side of your hosting (sites, emails,
  databases, and more), without the management and billing;
- **Technical access to servers**: available on the [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/).
  Your network administrator can manage firewall rules, the email sending queue, and more.

## Technical permissions

Your organization might split technical responsibilities for your accounts or servers between several people, groups
of people, or external subcontractors who need even restricted access. So you can define permissions per **service**
and per **account** or **server**.

### Per account

A profile that has permissions on the account has access to the _Server status_ menu.

- **Technical contact**: get alerted when our teams open a technical ticket about the account;
- **Usage**: track the usage of the account (_Usage_ and _Advanced > Logs_ menus);
- **Resources**: for accounts on the [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/), manage
  [probes](/en/docs/web-hosting/sites/customizing/use-probes/) (_Web > Probes_ menu) and
  [resources](/en/docs/technical-specifications/system-resources-alerts-and-limitations/) (_Advanced > Resources_
  menu);
- **[Statistics](/en/docs/web-hosting/analytics/)**: analyze the visits to your sites (_Web > Analytics_ menu);
- **[Sites](/en/docs/web-hosting/sites/)**: configure websites and the Apache environment (_Web > Sites_ and
  _Web > Configuration_ menus);
- **[Domains](/en/docs/domains/)**: manage the technical side of domains and their DNS (_Domains_ menu). All billable
  operations also require the **Billing** permission on the owner profile;
- **[Emails](/en/docs/emails/)** (_Emails > Addresses_, _Emails > Mailing lists_, and _Emails > Configuration_ menus);
- **[Sent email history](/en/docs/emails/outgoing-emails/check-email-sending/)** (_Emails > History_ menu);
- **[Databases](/en/docs/web-hosting/databases/)** (_Databases_ menu);
- **[FTP](/en/docs/web-hosting/remote-access/ftp/)** (_Remote access > FTP_ menu);
- **[SSH](/en/docs/web-hosting/remote-access/ssh/)** (_Remote access > SSH_ menu);
- **[WebDAV](/en/docs/web-hosting/remote-access/webdav/)** (_Remote access > WebDAV_ menu);
- **[Environment](/en/docs/web-hosting/languages/)**: configure programming languages (_Environment_ menu);
- **Processes**: analyze or kill running processes (_Advanced > Processes_ menu);
- **[IP addresses](/en/docs/web-hosting/dedicated-ip-addresses/)**: rent dedicated IP addresses for HTTP or SMTP
  (_Advanced > IP addresses_ menu);
- **[SSL certificates](/en/docs/web-hosting/sites/ssl-tls/)** (_Advanced > SSL certificates_ menu);
- **[Migration](/en/docs/technical-specifications/migrations/)** (_Advanced > Migrations_ menu);
- **[Scheduled tasks](/en/docs/web-hosting/tasks/)** (_Advanced > Scheduled tasks_ menu);
- **[Backups](/en/docs/web-hosting/backups/)** (_Advanced > Restore a backup_ menu);
- **[Services](/en/docs/web-hosting/services/)** (_Advanced > Services_ menu).

### Per server

A profile that has permissions on the server has access to the _Configuration_ menu.

- **Technical contact**: get alerted when our teams open a technical ticket about a server;
- **[SSH users](/en/docs/web-hosting/remote-access/ssh/install-globally-ssh-keys/)**: install SSH keys for simpler
  access to the accounts (_SSH keys_ menu);
- **[Firewall rules](/en/docs/technical-specifications/configure-firewall/)**: create firewall rules and view the
  automatic IP bans at the server level (_Firewall_ menu);
- **SMTP configuration**: manage the email sending queue, the SMTP relay, and the spam score (_SMTP_ menu);
- **Database users**: give global access to the databases of all accounts (_MySQL users_ menu);
- **SSL configuration**: choose the SSL certificate that the server returns (`*.alwaysdata.net` by default) and the
  [TLS configuration](/en/docs/web-hosting/sites/ssl-tls/configure-tls/) of the server (_SSL_ menu);
- **HTTP configuration**: choose a website as the
  [default home page](/en/docs/web-hosting/sites/misc/#default-http-site) and the
  [log retention period](/en/docs/web-hosting/remote-access/admin-directory/#logs) (_HTTP_ menu);
- **Usage**: access information about your server (_Accounts_ and _Server status_ menus). To open accounts on the
  server, you also need the **Account management** permission on the owner profile;
- **[Resources](/en/docs/technical-specifications/system-resources-alerts-and-limitations/)**: change the resource
  limits per account—RAM, CPU, and disk space (_Resources_ menu);
- **[Migration](/en/docs/technical-specifications/migrations/)** (_Migrations_ menu).

## 2FA required

When you select the **2FA required** checkbox, the user must log in with
[two-factor authentication](/en/docs/admin-billing/profile/two-factor-authentication/) to access the menus that you
granted them.

## My permissions

To remove the permissions that you have on other profiles, use the **Permissions > My permissions** menu. You can't
remove them individually: all of them are removed.

## Miscellaneous

If you grant permissions to an email address that has no alwaysdata profile, then this person receives an email to set
up their profile.
