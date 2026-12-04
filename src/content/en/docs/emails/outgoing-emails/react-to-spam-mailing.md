---
title: React to spam sending
eleventyNavigation:
  key: React to spam sending
  parent: Outgoing emails
  order: 99
---

Spam is sent for three main reasons:

- [an infected website](/en/docs/web-hosting/sites/troubleshooting/clean-up-a-site/);
- an attack on a website form;
- a stolen password.

This page covers the last two reasons.

## Attack on a form

When the alwaysdata team detects spam sent through an attack on a form, the team does the following:

- stops the sending by disabling `POST` requests on the site;
- deletes all of the related emails that are waiting to be sent;
- notifies the user.

The user must then improve the protection of the form—for example, with a
[CAPTCHA](https://en.wikipedia.org/wiki/CAPTCHA).

The [WAF](/en/docs/web-hosting/sites/customizing/waf/) can block some attacks.

## Stolen password

In this case, the alwaysdata team does the following:

- stops the sending by changing the password of the email address;
- deletes all of the related emails that are waiting to be sent;
- notifies the user.

The user can then set a new, **more secure** password to access the address again.

> [!CAUTION] Caution
> If the problem happens again, the alwaysdata team can _suspend_ the account until the user responds.

<!-- -->

> [!TIP] Tip
> Check whether your email address [was compromised](https://haveibeenpwned.com/).
