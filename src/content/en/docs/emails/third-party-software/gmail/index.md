---
title: Configure Gmail
eleventyNavigation:
  key: Configure Gmail
  parent: Third-party software
  order: 3
---

Our examples use the following information:

- Account name: `test`
- Email address: `test@alwaysdata.net`

Replace them with your own login information:

|Server|Service|Information||
|---|---|---|---|
|Incoming|POP3|POP server|pop-*[account]*.alwaysdata.net|
|||Username|Your email address—for example, *contact\@example.org*|
|||Password|The password of your email address|
|||Port|995|
|Outgoing|SMTP|SMTP server|smtp-*[account]*.alwaysdata.net|
|||Username|Your email address—for example, *contact\@example.org*|
|||Password|The password of your email address|
||||Don't treat as an alias|
|||Port|465|
||||Secured connection|

> [!TIP] Tip
> Replace *contact\@example.org* with your email address. You define it in the **Emails > Addresses** menu of our
> administration interface.

## Web browser

Go to **Settings > Accounts and Import**.

![Gmail: interface](images/gmail_interface.png)
![Gmail: account settings](images/gmail_interface2.png)

### Incoming mail (IMAP or POP)

Go to **Add a mail account > Import emails from my other account (POP3)**.

Select "Always use a secure connection (SSL) when retrieving mail".

> [!CAUTION] Caution
> This is a POP3 connection: Gmail retrieves the emails and stores them on its own servers.

![Gmail: create a POP account](images/gmail_add-pop.png)
![Gmail: create a POP account - result](images/gmail_add-pop-final.png)

### Outgoing mail (SMTP)

Go to **Add another email address**.

- Clear the **Treat as an alias** checkbox.

![Gmail: create an SMTP account](images/gmail_add-smtp.png)
![Gmail: create an SMTP account - result](images/gmail_add-smtp-final.png)

## Mobile

Go to **Settings > Add account > Other**.

![Gmail on mobile](images/gmail_mobile.png)

- For *outgoing* mail, select the **Require sign-in** checkbox.
