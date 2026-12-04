---
title: Add a filtering rule
eleventyNavigation:
  key: Add a filtering rule
  parent: Incoming emails
  order: 1
---

To manage your emails and sort them automatically, use filtering rules. You can create these rules in the email client
or on the email server.

To create them on the email server, go to **Emails > Addresses > Edit** the address **> Filtering rules**.
![](images/filter-rule1.png)

This page lists your rules and lets you add new ones.

![](images/filter-rule2.png)
![Add a filtering rule](images/filter-rule3.png)

Filtering rules are converted to the [Sieve](http://sieve.info/) format. You can find them in the
`/home/[account]/admin/mail/[domain]/[local-part]/filter.sieve` file of your file space.

> [!TIP] Tip
> To create more complex rules, use [Sieve rules](/en/docs/emails/incoming-emails/use-sieve-scripts/).

---

- [API resource](https://api.alwaysdata.com/v1/mailbox/rule/doc/)
