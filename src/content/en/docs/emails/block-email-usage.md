---
title: Block email usage
eleventyNavigation:
  key: Block email usage
  parent: Emails
  order: 98
---

At alwaysdata, you manage DNS in the **Domains > Details of [example.org] - ⚙️ > DNS records** menu.

The system creates `MX`, `SPF`, and `DMARC` DNS records by default. Records of these types that you add take precedence
over the records that the system created.

## Block incoming emails

Don't create an email address at your email provider, or add an `MX` record that points to a nonexistent value at your
DNS provider, or both. Senders then receive an error.

For example, you can create the following record:

|Type|Hostname|Value|Priority|
|---|---|---|---|
|`MX`|[empty or @, depending on the DNS provider]|`/dev/null`|1|

## Block outgoing emails

This prevents attackers from impersonating you by sending emails with your domain in the FROM field.

Create the following DNS records:

|Type|Hostname|Value|
|---|---|---|
|`TXT`|[empty or @, depending on the DNS provider]|`v=spf1 -all`|
|`TXT`|`_dmarc`|`v=DMARC1; p=reject;`|

These records tell recipient servers to reject emails that use your domain:

- the `SPF` record states that no SMTP server is allowed to send emails for your domain;
- the `DMARC` record states that recipient servers must therefore reject all of the emails sent from your domain.
