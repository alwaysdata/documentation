---
title: SMTP relay
eleventyNavigation:
  key: SMTP relay
  parent: Outgoing emails
  order: 10
---

An SMTP relay lets you use an external third-party server to send emails. For example, an SMTP relay is useful to do
the following:

- protect the reputation of your alwaysdata server;
- use specialized services.

This option is available on the alwaysdata [Private Cloud plans](/en/docs/admin-billing/billing/private-cloud-prices/).

## Set up an SMTP relay

Go to the **SMTP > Settings** menu of your server, and then enter the authentication information of the SMTP relay.

![](images/smtp-parameters.png)

All of the emails sent by the server then go through the relay server.
