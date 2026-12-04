---
title: Use external MX servers
eleventyNavigation:
  key: Use external MX
  parent: DNS management
  order: 5
---

To use the mail server of another provider, you must change the [MX records](https://en.wikipedia.org/wiki/MX_record).
These records determine the server that receives email.

1. Go to **Domains > Details of [example.org] - 🔎 > DNS records**.
![](images/admin-panel_dns-record-list.png)
2. Choose **Add a DNS record**.
3. Fill in the form.
![](images/admin-panel_add-mx.png)

This automatically disables our MX records.

> [!CAUTION] Warning
> Don't enter the root domain in **Hostname**.
> For example, if you enter _example.org_ in this field, then you create a record for _example.org.example.org_.

<!-- -->

> [!NOTE]
> Some providers use `@` as the hostname for the empty subdomain. With alwaysdata, leave the **Hostname** field empty.

## MX servers of different providers

| Provider | TTL | Priority | Value |
| --- | --- | --- | --- |
| Gandi | 10800 | 10 | spool.mail.gandi.net |
| | 10800 | 50 | fb.mail.gandi.net |
| GSuite | 3600 | 1 | aspmx.l.google.com |
| | 3600 | 5 | alt1.aspmx.l.google.com |
| | 3600 | 5 | alt2.aspmx.l.google.com |
| | 3600 | 10 | alt3.aspmx.l.google.com |
| | 3600 | 10 | alt4.aspmx.l.google.com |
| Microsoft Outlook | 3600 | 1 | [id_mx_microsoft].mail.protection.outlook.com |
| OVH | 3600 | 1 | mx0.mail.ovh.net |
| | 3600 | 5 | mx1.mail.ovh.net |
| | 3600 | 50 | mx2.mail.ovh.net |
| | 3600 | 100 | mx3.mail.ovh.net |

> [!NOTE]
> Microsoft randomly generates `[id_mx_microsoft]` based on the domain name.

## Bypass the MX servers

You might need to bypass external MX servers to reach the alwaysdata MX servers directly.

To send an email to `foobar@example.org` through the alwaysdata MX servers (while the MX servers of `example.org` are
external), do the following:

- Create the [email address](/en/docs/emails/create-an-email-address/) in the administration interface.
- Send an email to one of the following addresses:
  - `foobar%example.org@mx.alwaysdata.com` if the account is on the Public Cloud
  - `foobar%example.org@server.alwaysdata.com` if the account is on a Private Cloud (replace `server` with the name of
    the server)
