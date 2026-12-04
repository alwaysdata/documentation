---
title: Transfer a domain to another provider
eleventyNavigation:
  key: Outgoing transfer
  parent: Domains
  order: 10
---

To transfer a domain to another provider, start the order at the new provider.

## Prepare the transfer

Before the owner starts the operation, they must do the following:

- remove the transfer protection
- check that the owner details are correct and visible in the `whois`[^1]
- get the authorization code

You can find this information in the **Domains > Details of [example.org] - 🔎** tab:
![](images/admin-panel_domain-details.png)

The owner can also disable [DNSSEC](/en/docs/domains/dns-management/dnssec/) to avoid *possible* issues.

>[!NOTE]
A transfer can't happen within 60 days after the domain was created or previously transferred.

[^1]: For more information, see [whois](https://en.wikipedia.org/wiki/WHOIS).
