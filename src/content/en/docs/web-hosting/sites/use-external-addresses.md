---
title: Use external addresses
eleventyNavigation:
  key: Use external addresses
  parent: Sites
  order: 2
---

To use your own addresses without [managing your domain](/en/docs/domains/add-an-external-domain/) at alwaysdata,
follow these steps:

1. At the DNS provider of the domain, create [DNS
   records](https://en.wikipedia.org/wiki/List_of_DNS_record_types) that point to your alwaysdata account.

    - The server that hosts an account can change. We recommend *CNAME* records with the value
      `<account>.alwaysdata.net`, where `<account>` is the name of the account, rather than *A* or *AAAA* records.

   > [!TIP] Tip
   > *CNAME* isn't available for the empty subdomain. In this case, use *A*, *AAAA*, or *ALIAS* records with the IP
   > address of the HTTP server as the value. You can find this address in the **Advanced > Server status** section of
   > the administration interface.

2. In the administration interface, [declare the addresses](/en/docs/web-hosting/sites/add-a-site/) in
   **Web > Sites**.
