---
title: Miscellaneous questions
eleventyNavigation:
  key: Mailing lists - Miscellaneous questions
  parent: Mailing lists
  order: 90
---

## Mailing lists and DMARC authentication

When Mailman redistributes a message, it modifies the message. Also, the list server sends the message again, but the
displayed sender (From) is still a personal address. For these two reasons,
[DMARC authentication](/en/docs/emails/outgoing-emails/set-up-spf-dkim-dmarc/) can fail.

To fix this issue, enable sender rewriting in the list settings in Postorius: in **Settings > DMARC Mitigations**,
select the "Replace From: with list address" action, and then enable "DMARC Mitigate unconditionally".

The messages then appear as sent by `Name via list-name <list@domain.tld>`. The address of the sender is placed in the
Reply-To header so that replies reach the sender. The messages are DKIM-signed for the domain of the list and pass DMARC
checks.
