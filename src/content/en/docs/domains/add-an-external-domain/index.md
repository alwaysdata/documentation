---
title: Add an external domain
eleventyNavigation:
  key: Add an external domain
  parent: Domains
  order: 3
---

This free operation transfers the _technical_ management of the domain without changing its _administrative_
management (its registrar). To move all of the management to alwaysdata, [transfer the
domain](/en/docs/domains/transfer-a-domain/) instead.

Here, you add the domain and **change the DNS servers** at the registrar to `dns1.alwaysdata.com` and
`dns2.alwaysdata.com`.

1. In the administration interface, go to **Domains > Add a domain name**.
   ![](images/admin-panel_domain-list.png)
2. Enter the domain names that you want to add.
   ![](images/admin-panel_add-domain-1.png)

   > [!NOTE]
   > Enter only the domain, without the subdomain—for example, `example.org`, not `www.example.org`.

3. Choose to **manage** it.
   ![](images/admin-panel_add-domain-2.png)

The domain appears as an _external domain_ in the list.

![](images/admin-panel_domain-list2.png)

You can then create [email addresses](/en/docs/emails/create-an-email-address/) and
[websites](/en/docs/web-hosting/sites/add-a-site/), and manage [DNS records](/en/docs/domains/dns-management/).

> [!WARNING] Warning
> If you need to keep some DNS records—for example, to keep your email provider—then prepare the [DNS
> zone](/en/docs/domains/dns-management/add-dns/) before you change the DNS servers.
