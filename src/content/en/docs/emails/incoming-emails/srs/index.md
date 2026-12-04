---
title: Sender Rewriting Scheme
eleventyNavigation:
  key: Sender Rewriting Scheme
  parent: Incoming emails
  order: 3
---

[Sender Rewriting Scheme](https://en.wikipedia.org/wiki/Sender_Rewriting_Scheme) (SRS) rewrites the sender address on
the envelope of emails to avoid [SPF](https://en.wikipedia.org/wiki/Sender_Policy_Framework)[^1] blocks. This improves
the deliverability of **redirected** emails.

![](images/srs.png)

## Enable SRS at alwaysdata

To enable SRS, go to the **Emails > Addresses > Edit the [email address] - ⚙️ > Redirection > Use SRS** menu.

![](images/redirect.png)

## Notes

When you enable SRS, the `ENVELOPE FROM` and the `HEADER FROM` or `FROM` no longer match. SRS lets the email pass SPF,
but it still doesn't pass DMARC. DMARC validation then depends only on a valid DKIM signature.

> Icons: The Noun Project

[^1]: [set up SPF at alwaysdata](/en/docs/emails/outgoing-emails/set-up-spf-dkim-dmarc/#sender-policy-framework)
