---
title: Improve email deliverability
eleventyNavigation:
  key: "Deliverability: best practices"
  parent: Outgoing emails
  order: 1
---

Whether your mailboxes are hosted on the Public Cloud or in a dedicated environment, the deliverability of your messages
is very important. Both the hosting provider and its users can work to improve it.

## Sender

- Check the sender name and the sending email address.
- Use [authentication protocols](/en/docs/emails/outgoing-emails/set-up-spf-dkim-dmarc/).
- The _ENVELOPE FROM_ in your headers must match the _FROM_ or _HEADER FROM_.

## Recipients

- Remove nonexistent or inactive addresses.
- Check the addresses for spelling mistakes.
- Avoid mass sending.
- When you send an email to a group, enter the email addresses in the `Cc` or `Bcc` field rather than one after the
  other in the `To` field.

## Content

- Avoid the following:
  - HTML;
  - too many punctuation marks in a row;
  - red text;
  - text in capital letters;
  - [spam words](https://www.pme-web.com/wp-content/uploads/2014/08/Emailing-Guide-Ultime-des-Mots-Interdits-PME-Web.pdf).
- Write a clear email subject.

## Email marketing

To check that you follow best practices, make sure that you can answer "yes" to the following questions:

- Did the recipient explicitly agree to receive these emails?
- Is an unsubscribe link available, easy to find, and working?

## Scoring system

To prevent abuse and improve the deliverability of the emails sent by its servers, alwaysdata uses a scoring system.
This system is based on several criteria, such as content analysis and sending frequency.

The lower the score, the better the email is rated and the more likely it is to be sent. On the Public Cloud, any email
with a score higher than _3_ is blocked. On the [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/),
the default value is _5_, and you can change it in the **SMTP > Settings** tab of your server. You can't disable the
scoring system.

> [!NOTE]
> This score applies only to sending from our servers. It has no effect on how the recipient server handles the
> message.

Depending on this score, the message is sent from an IP address with a better or worse reputation. If you improve the
quality of your emails and how you send them, your messages are less likely to be considered spam.

This system uses [Rspamd](https://rspamd.com/) and a set of rules specific to alwaysdata.

To avoid depending on abuse by other users of the same email server, rent a [dedicated
IP address](/en/docs/web-hosting/dedicated-ip-addresses/) in the **Advanced > IP addresses** tab of the account. You can
then choose which emails this IP address sends, based on the score that the antispam gives them.

## Notes

- The size limit of sent emails is **50 MB**.

---
Test your deliverability: [Mail tester](https://www.mail-tester.com/), [Experte.com](https://www.experte.com/spam-checker)
