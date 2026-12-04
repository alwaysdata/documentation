---
title: Transfer a domain
eleventyNavigation:
  key: Transfer a domain
  parent: Domains
  order: 2
---

This [paid](https://www.alwaysdata.com/en/domains/#main) operation transfers the _administrative_ management of your
domain to alwaysdata.

> [!CAUTION] Warning
> To transfer the domain to another alwaysdata customer, [move the domain](/en/docs/domains/move-a-domain/) instead.

## Prepare the transfer

Before the owner starts the operation, they must do the following:

- remove the transfer protection
- check that the owner details are correct and visible in the `whois` [^1]
- get the authorization code
- back up their data (especially emails)

A transfer can't happen within 60 days after the domain was created or previously transferred.

> [!TIP] Tip
> To avoid waiting for the administrative transfer, you can transfer the [technical
> management](/en/docs/domains/add-an-external-domain/) first.

## Start the transfer

1. In the administration interface, go to **Domains > Add a domain name**.

    ![](images/admin-panel_domain-list.png)

    If the domain is already [added](/en/docs/domains/add-an-external-domain/) to the alwaysdata interface, then you
    can transfer it in **Domains > Details** of the domain **> Transfer**.

    ![](images/admin-panel_transfer-domain.png)

2. Enter the domain names that you want to transfer.

    ![](images/admin-panel_add-domain-1.png)

   > [!WARNING] Warning
   > Enter only the domain, without the subdomain.
   > For example, `example.org`, not `www.example.org`.

3. Choose to **transfer** it.
    ![](images/admin-panel_add-domain-2.png)

4.
    - Enter the _authorization code_ if the extension requires it.
    - Choose whether to use our DNS servers. If you use them, then the technical management of the domain is also
      transferred to alwaysdata.
    - Enter the details of the owner contact. These details depend on the extension.

    ![](images/admin-panel_add-domain-3.png)

> [!CAUTION] Warning
> For some extensions, a validation email is sent. If you don't validate it, then the transfer is canceled.

<!-- -->

> [!NOTE]
> A transfer takes 6-8 days on average. Your current provider can speed it up if you contact them.

### Special cases

The IPS tag that [Nominet](https://registrars.nominet.uk/), the `.uk` registry, requires is **GANDI**.

## Prepare the domain

During the transfer, the domain appears in the administration interface as an _External domain_ with an operation in
progress. You can prepare our servers:

- Update your [DNS records](/en/docs/domains/dns-management/add-dns/) if you use other servers for some services.
- Create the [email addresses](/en/docs/emails/create-an-email-address/).

For the website, you have several options:

- Add the addresses before they point to our servers. In this case, the generation of [Let's Encrypt SSL
  certificates](/en/docs/web-hosting/sites/ssl-tls/lets-encrypt/) can be delayed.
- Prepare the site on another address, and add the addresses to the site at the last moment. The site can then be
  unavailable for a while.

---

## Links

- [Transfers: error codes](/en/docs/domains/troubleshooting/#transfer)

[^1]: For more information, see [whois](https://en.wikipedia.org/wiki/WHOIS).
