---
title: Configure Mail (Apple/iOS)
eleventyNavigation:
  key: Configure Mail (Apple/iOS)
  parent: Third-party software
  order: 2
---

Our examples use the following information:

- Account name: `test`
- Email address: `test@alwaysdata.net`

Replace them with your own login information:

|Server|Service|Information||
|---|---|---|---|
|Incoming|IMAP|Hostname|imap-*[account]*.alwaysdata.net|
|||Port|993|
|||Username|Your email address—for example, *contact\@example.org*|
|||Password|The password of your email address|
|||Authentication method|Password|
||POP3|Hostname|pop-*[account]*.alwaysdata.net|
|||Port|995|
|||Username|Your email address—for example, *contact\@example.org*|
|||Password|The password of your email address|
|||Authentication method|Password|
|Outgoing|SMTP|Hostname|smtp-*[account]*.alwaysdata.net|
|||Port|465|
|||Username|Your email address—for example, *contact\@example.org*|
|||Password|The password of your email address|
|||Authentication method|Password|

> [!TIP] Tip
> Replace *contact\@example.org* with your email address. You define it in the **Emails > Addresses** menu of our
> administration interface.

## macOS: Mail app

Go to **File > Add Account > Other Mail Account**.

- Enter the login information, and then choose IMAP or POP for *incoming* mail.
- If you receive an SSL error message, click **Connect** anyway. You can then enter the login information again.

Keep password authentication.

## iOS (iPhone, iPad): Mail app

Go to **Settings > Passwords & Accounts > Add Account > Other > Add Mail Account**.
![Mail on mobile](images/mail_ipad.png)
