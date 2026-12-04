---
title: Configure Outlook
eleventyNavigation:
  key: Configure Outlook
  parent: Third-party software
  order: 4
---

## General

> [!TIP] Tip
> For domains that use our DNS servers, you can use Outlook *autoconfiguration*. Enter your username, which is your email
> address, and your password. Outlook generates the other settings automatically.

|Server|Service|Information||
|---|---|---|---|
|Incoming|IMAP|Server|imap-*[account]*.alwaysdata.net|
|||Port|993|
|||Encryption method|Chosen automatically|
|||Authentication method|Require logon using Secure Password Authentication (SPA)|
|||Email address|Your email address—for example, *contact\@example.org*|
|||Password|The password of your email address|
||POP3|Server|pop-*[account]*.alwaysdata.net|
|||Port|995|
|||Encryption method|Chosen automatically|
|||Authentication method|Require logon using Secure Password Authentication (SPA)|
|||Email address|Your email address—for example, *contact\@example.org*|
|||Password|The password of your email address|
|Outgoing|SMTP|Server|smtp-*[account]*.alwaysdata.net|
|||Port|465|
|||Encryption method|Chosen automatically|
|||Authentication method|Require logon using Secure Password Authentication (SPA)|
|||Email address|Your email address—for example, *contact\@example.org*|
|||Password|The password of your email address|

Replace *`[account]`* with the name of your account and *`contact@example.org`* with your email address. They're
defined in the **Emails > Addresses** menu of our administration interface.

## Screenshots

Our example uses the following information. Replace it with your own login information:

- Account name: `test`
- Email address: `test@alwaysdata.net`

### Computer

Go to **File > Info > Add Account**.

![Outlook: mail interface](images/outlook_desktop_interface2.png)
![Outlook: File menu](images/outlook_desktop_interface1.png)

![Outlook: add an account](images/outlook_desktop.png)

- Configure the account manually.
- Choose POP or IMAP.
- Select the **Require logon using Secure Password Authentication (SPA)** checkboxes.

### Mobile

Go to **Get started**. If Outlook suggests account types, click **Skip**. Then click **Advanced > IMAP** or **POP3**.

![Outlook on mobile](images/outlook_mobile.png)

To enter the *hostnames*, click **Advanced settings**.
