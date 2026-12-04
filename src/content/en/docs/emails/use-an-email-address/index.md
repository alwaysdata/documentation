---
title: Read emails
eleventyNavigation:
  key: Read emails
  parent: Emails
  order: 2
---

You can read your emails in several ways. The two most common ways are described below.

## Email client

To configure email software on your computer or any other device, enter the following information.

|Server|Service|Information|
|---|---|---|
|Incoming|[IMAP](https://en.wikipedia.org/wiki/Internet_Message_Access_Protocol)|Host: **imap-[account].alwaysdata.net**|
|||Port: **993 (SSL/TLS)**|
|||Alternative port: 143 (STARTTLS)|
|||Login: **email address** and its **password**|
||[POP3](https://en.wikipedia.org/wiki/Post_Office_Protocol)|Host: **pop-[account].alwaysdata.net**|
|||Port: **995 (SSL/TLS)**|
|||Alternative port: 110 (STARTTLS)|
|||Login: **email address** and its **password**|
|Outgoing|[SMTP](https://en.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol)|Host: **smtp-[account].alwaysdata.net**|
|||Port: **465 (SSL/TLS)**|
|||Alternative port: 587 (STARTTLS)|
|||Login: **email address** and its **password**|

> [!NOTE]
> Replace [account] with the name of your account, which you chose when you created it.

Our SMTP server **requires** password authentication. Enter the same credentials as for the incoming server.

You can also use the SMTP server of your internet service provider.

* [Configure Apple/iOS](/en/docs/emails/third-party-software/apple-ios/)
* [Configure Gmail](/en/docs/emails/third-party-software/gmail/)
* [Configure Mozilla Thunderbird](/en/docs/emails/third-party-software/thunderbird/)
* [Configure Outlook](/en/docs/emails/third-party-software/outlook/)

## Webmail

To read your mailbox in a browser, use [our webmail, Roundcube](https://webmail.alwaysdata.com). Log in with the email
address that you want to read and its password.

By default, the webmail uses the language of the user's web browser at the first login. To change the language, click
**Settings** in the upper-right corner, and then click **User Interface > Language**.

![](images/roundcube_change-parameter-1.png)

![](images/roundcube_change-parameter-2.png)

> [!TIP] Tip
> If you change your password in the webmail, log out and then log in again.

## Notes

* Emails are stored in the [Maildir](https://en.wikipedia.org/wiki/Maildir) format in the `/home/[account]/admin/mail`
  directory.
* If the recipient MX server isn't available, the email is kept for up to 5 days, and sending is retried regularly.
* The size limit of sent emails is **50 MB**.
* Services hosted on the alwaysdata servers, such as a website or a scheduled task, don't need SMTP authentication.
