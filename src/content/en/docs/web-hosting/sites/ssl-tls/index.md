---
title: SSL/TLS
eleventyNavigation:
  key: SSL/TLS
  parent: Sites
  order: 5
---

An SSL/TLS layer secures all services: HTTP, but also remote access, databases, emails, and others.

- [Let's Encrypt certificates](/en/docs/web-hosting/sites/ssl-tls/lets-encrypt/)
- [Redirect HTTP to HTTPS](/en/docs/web-hosting/sites/ssl-tls/redirect-http-to-https/)
- [Generate a CSR](/en/docs/web-hosting/sites/ssl-tls/csr/)
- [Add an SSL certificate](/en/docs/web-hosting/sites/ssl-tls/add-a-ssl-certificate/)
- [Renew an SSL certificate](/en/docs/web-hosting/sites/ssl-tls/renew-a-ssl-certificate/)
- [Certificate priority](/en/docs/web-hosting/sites/ssl-tls/certificates-priorities/)

<!-- -->

- [API resource](https://api.alwaysdata.com/v1/ssl/doc/)
- [Configure TLS](/en/docs/web-hosting/sites/ssl-tls/configure-tls/)
- [Implement HSTS](/en/docs/web-hosting/sites/ssl-tls/hsts/)
- [Miscellaneous questions](/en/docs/web-hosting/sites/ssl-tls/misc/)

<!-- -->

- Check the certificate returned for a hostname and its configuration: [SSL Labs](https://www.ssllabs.com), [SSL
  Tools](https://ssl-tools.net/), or [Security Headers](https://securityheaders.com).
- Find mixed content [^1] on your website: [Why no Padlock](https://www.whynopadlock.com/).

[^1]: Browsers return the `Mixed content` error when a website uses HTTPS but serves images, videos, scripts, or styles over HTTP.
