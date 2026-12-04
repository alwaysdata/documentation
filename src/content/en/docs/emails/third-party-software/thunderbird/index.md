---
title: Configure Thunderbird
eleventyNavigation:
  key: Configure Thunderbird
  parent: Third-party software
  order: 5
---

## General

> [!TIP] Tip
> For domains that use our DNS servers, you can use Thunderbird *autoconfiguration*. Enter your username, which is your
> email address, and your password. Thunderbird generates the other settings automatically.

|Server|Service|Information||
|---|---|---|---|
|Incoming|IMAP|Hostname|imap-*[account]*.alwaysdata.net|
|||Port|993|
|||Connection security|Chosen automatically|
|||Authentication method|Normal password|
|||Username|Your email address—for example, *contact\@example.org*|
|||Password|The password of your email address|
||POP3|Hostname|pop-*[account]*.alwaysdata.net|
|||Port|995|
|||Connection security|Chosen automatically|
|||Authentication method|Normal password|
|||Username|Your email address—for example, *contact\@example.org*|
|||Password|The password of your email address|
|Outgoing|SMTP|Hostname|smtp-*[account]*.alwaysdata.net|
|||Port|465|
|||Connection security|Chosen automatically|
|||Authentication method|Normal password|
|||Username|Your email address—for example, *contact\@example.org*|
|||Password|The password of your email address|

> [!TIP] Tip
> Replace *contact\@example.org* with your email address. You define it in the **Emails > Addresses** menu of our
> administration interface.

## Screenshots

Our example uses the following information. Replace it with your own login information:

- Account name: `test`
- Email address: `test@alwaysdata.net`

Go to **Accounts > Set up an account: Email**.

![Thunderbird: create an account](images/thunderbird_new-account.png)

To edit the account after you create it, go to **Accounts > View settings for this account**, or go to **Edit > Account
Settings** in the menu bar:

- For *incoming* mail, go to **Server Settings**.
![Thunderbird: incoming server settings](images/thunderbird_imap-settings.png)
- For *outgoing* mail, go to **Outgoing Server (SMTP)**.
![Thunderbird: outgoing server settings](images/thunderbird_smtp-settings.png)
