---
title: Use Sieve scripts
eleventyNavigation:
  key: Use Sieve scripts
  parent: Incoming emails
  order: 4
---

[Sieve](http://sieve.info/) is a language that filters emails. Use it to add complex rules that you can't add with
[filtering rules](/en/docs/emails/incoming-emails/add-a-filter-rule/).

![](images/admin-panel_mailbox_sieve.png)

The final script is stored in the `/home/[account]/admin/mail/[domain]/[mailbox]/filter_user.sieve` file of your
account. You can read this file to debug your script, but you can't edit it.

## Supported extensions

|Extension|Description|
|---|---|
|body|Checks whether the body of an email contains one or more strings|
|comparator-i;ascii-numeric|Extracts numbers from text and compares them|
|copy|Specifies that a copy must be used to perform the action|
|date|Performs actions based on the date and time an email was sent or received|
|duplicate|Detects duplicates|
|editheader|Adds or removes text in headers|
|encoded-character|Allows numeric encoding of special characters|
|enotify|Sends notifications|
|envelope|Evaluates the envelope ("from", "to", and others)|
|environment|Tests labeled values of the execution environment|
|fileinto|Delivers the email to the specified folder|
|foreverypart|Runs commands on all of the MIME parts of the email|
|ihave|Tests whether a Sieve extension is available and, if it is, runs its action|
|imap4flags|Adds IMAP flags and keywords to messages|
|include|Includes a Sieve script in another one|
|index|Matches specific header fields by index|
|mailbox|Checks whether a specific folder exists|
|mime|Tests specific MIME parts of the message|
|extracttext|Extracts text from MIME parts|
|regex|Uses regular expressions|
|reject|Rejects the delivery of the message|
|relational|Allows relational comparisons|
|subaddress|Tests delimited elements of the local part of addresses|
|vacation|Sends automatic replies|
|variables|Adds variables|

## Examples

### Add a `<SPAM>` prefix to the subject of an email that contains a keyword in its subject or body

```sieve
require ["editheader", "variables", "body"] ;
if allof (
header :contains "subject" "word",
header :matches "Subject" "*"
)
{
deleteheader "Subject";
addheader "Subject" "<SPAM> ${1}";
}
elsif allof (
body :content "text" :contains "word",
header :matches "Subject" "*"
)
{
deleteheader "Subject";
addheader "Subject" "<SPAM> ${1}";
}
```

### Extract message headers in automatic replies

```sieve
require ["variables", "vacation"];

# Store the subject in a variable
if header :matches "Subject" "*" {
        set "subj" "**${1}**";
}

# Autoresponder
vacation
  :days 1
  :subject "Out of office [Was: ${subj}]"
"Hello,
we received your message:

${subj}

We're currently away and will reply when we return.";
```

---

## Links

- [RFC 5228](https://tools.ietf.org/html/rfc5228)
