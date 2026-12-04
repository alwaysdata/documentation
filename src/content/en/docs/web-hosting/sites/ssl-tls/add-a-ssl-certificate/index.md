---
title: Add an SSL certificate
eleventyNavigation:
  key: Add an SSL certificate
  parent: SSL/TLS
  order: 4
---

Add your certificate in the **Advanced > SSL certificates > Add an SSL certificate** section of your alwaysdata
interface.
![SSL certificates menu](images/admin-panel_ssl-list.png)
![Add a certificate](images/admin-panel_ssl-add.png)

The private key, the certificate, and the intermediate certificates must be in PEM format.

You can add certificates for a specific address, [SAN](https://en.wikipedia.org/wiki/Subject_Alternative_Name)
(multi-domain) certificates, or [wildcard](https://en.wikipedia.org/wiki/Wildcard_certificate) certificates.

If you don't have an SSL certificate, then you can use our [Let's Encrypt
certificates](/en/docs/web-hosting/sites/ssl-tls/lets-encrypt/), or buy one from an SSL certificate provider. To buy
one, give the provider the [CSR that you created](/en/docs/web-hosting/sites/ssl-tls/csr/).
