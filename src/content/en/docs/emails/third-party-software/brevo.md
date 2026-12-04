---
title: Authenticate your domain to use Brevo
eleventyNavigation:
  key: Use Brevo
  parent: Third-party software
  order: 6
---

Brevo, formerly Sendinblue, is a well-known email marketing platform. To improve the deliverability of the emails that
you send with Brevo, [authenticate them](/en/docs/emails/outgoing-emails/set-up-spf-dkim-dmarc/). To do so, create the
DNS records that Brevo gives you at your DNS provider. The following steps describe how to create them at alwaysdata.

Go to **Domains > Details of [example.org] -  ⚙️ > DNS records > Add a DNS record**.

|Type|Hostname|Value|
|---|---|---|
|TXT|[empty]|brevo-code:[given value]|
|CNAME|brevo1._domainkey|b1.[given value].dkim.brevo.com|
|CNAME|brevo2._domainkey|b2.[given value].dkim.brevo.com|

You must [add their
servers](https://help.brevo.com/hc/en-us/articles/4414335084434-Merge-multiple-SPF-records) by adding
`include:spf.brevo.com` to the existing SPF record. Example:

|Type|Hostname|Value|
|---|---|---|
|TXT|[empty]|v=spf1 include:_spf.alwaysdata.com include:spf.brevo.com ~all|

Brevo also requires changes to the DMARC record and the addition of `rua=mailto:rua@dmarc.brevo.com`:

|Type|Hostname|Value|
|---|---|---|
|TXT|_dmarc|`v=DMARC1; p=none; rua=mailto:rua@dmarc.brevo.com`|
