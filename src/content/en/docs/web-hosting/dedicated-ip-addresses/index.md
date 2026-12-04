---
title: Dedicated IP addresses
eleventyNavigation:
  key: Dedicated IP addresses
  parent: Web hosting
  order: 9
---

Whatever your environment[^1], you can rent IPv4 addresses in the **Advanced > IP addresses** menu. These IP addresses
aren't shared. They cost €5 per month or €60 per year, including VAT[^2].

## HTTP

After you rent the IP address, follow these steps:

- If our DNS servers manage the domain, then link the IP address to an address in **Advanced > IP addresses**.
- If the domain uses other DNS servers, then create an **A DNS record** that points to the dedicated IP address at your
  DNS provider.

> [!NOTE]
> This IP address handles incoming requests, but outgoing requests still use the IP address of the HTTP server of the
> account. The **Advanced > Server status** menu shows this IP address.

## SMTP

This IP address sends emails.

After you rent the IP address, you can select which emails use it, based on the
[score that the antispam gives them](/en/docs/emails/outgoing-emails/delivery/#scoring-system):

![](images/dedicated-ip-smtp.png)

> [!NOTE]
> The lower the score, the better the email is rated.

[^1]: These IP addresses are available on all of our plans. Don't confuse them with our [Private Cloud plans](/en/docs/admin-billing/billing/choose-its-paas/).
[^2]: For an annual commitment, contact [support](https://admin.alwaysdata.com/support/add/).
