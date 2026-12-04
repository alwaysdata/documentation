---
title: Check whether an email was sent
eleventyNavigation:
  key: Check email sending
  parent: Outgoing emails
  order: 3
---

The sending logs are available in the **Emails > History** menu.

![](images/history.png)

- *[Score](/en/docs/emails/outgoing-emails/delivery/#scoring-system)*: the score given by the alwaysdata antispam, which
  determines whether an email is sent[^1].
- *Blocked*: whether the alwaysdata antispam blocked the email. Don't confuse this with a *bounce*[^2], which covers
  other reasons.

![](images/example.png)

- *Internal score*: the score given by the alwaysdata antispam.
- *Internal report*: the details of the score given by the alwaysdata antispam. This score takes the Rspamd score into
  account.
- *SPAM score*: the [Rspamd](https://www.rspamd.com/) score.
- *SPAM report*: the details of the Rspamd score.

By default, only the emails sent during the last 7 days are displayed. To find other emails, use the filters.

[^1]: on shared servers, an email with a score higher than 3 isn't sent. On the Private Cloud, the default value is 5, and you can change it.
[^2]: for example, a block by our antispam, a rejection by the recipient servers, or no response from them for several days. The sender then receives a *Mail delivery failed* message that gives the reasons for the bounce.
