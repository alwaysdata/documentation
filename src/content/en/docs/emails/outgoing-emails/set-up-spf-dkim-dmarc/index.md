---
title: Set up SPF, DKIM, and DMARC
eleventyNavigation:
  key: Set up SPF, DKIM, and DMARC
  parent: Outgoing emails
  order: 2
---

The following three methods authenticate your emails and reduce email abuse, such as spam and phishing.

## Sender Policy Framework

[SPF](https://en.wikipedia.org/wiki/Sender_Policy_Framework) sends a `TXT` DNS query for the domain of the sender
\("_MAIL FROM_" in the message headers). The query returns the list of servers that are allowed to send emails, and SPF
compares this list with the IP address of the sending server.

![](images/globalcyberalliance-spf.png)

### Parameters

|Mechanism||
|---|---|
|ALL|Default result|
|A|An _IN A (or AAAA)_ record that can be resolved as the sender address|
|IP4|IPv4 range|
|IP6|IPv6 range|
|MX|A _Mail eXchanger_ record that points to the sender address|
|EXISTS|The domain resolves to any address|
|INCLUDE|An included rule passes the test|
|PTR|The domain of the IP address matches the specified domain, and this domain points back to the IP address|

|Qualifier||
|---|---|
|+|Pass|
|?|Neutral|
|~|"_SOFTFAIL_" (email accepted but marked)|
|-|Fail (email usually rejected)|

|Modifier||
|---|---|
|exp=some.example.org|Gets the reason for failed results|
|redirect=some.example.org|Links to a rule record of another domain|

> [!CAUTION] Caution
> SPF can affect email redirections because the sending server isn't necessarily the email server of the original
> sender.

#### At alwaysdata

The system creates an SPF record by default. You can find it in the **DNS records** tab of the domain:

![](images/spf-record.png)

- `include:_spf.alwaysdata.com` **explicitly allows our servers** to send emails.
- `~all` returns a "SOFTFAIL" for other sending servers.

If the domain doesn't use the alwaysdata DNS servers, add `include:_spf.alwaysdata.com` to the SPF record at your DNS
provider.

### Links

- [RFC 7208](https://tools.ietf.org/html/rfc7208)
- [RFC 7372 - section 3.2](https://tools.ietf.org/html/rfc7372)
- [RFC 4408](https://tools.ietf.org/html/rfc4408)

## DomainKeys Identified Mail

[DKIM](https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail) authenticates the domain name by adding a signature to
all outgoing emails. DKIM uses two keys:

- a private key, which the sending email servers of the domain know and keep secret;
- a public key, which is a `TXT` DNS record.

![](images/globalcyberalliance-dkim.png)

### At alwaysdata

The system creates a key pair by default. You can find the public key, which is the `TXT` record, in the **DNS
records** tab of the domain:

![](images/dkim-record.png)

If the domain doesn't use the alwaysdata DNS servers, copy this record to your DNS provider.

> You can generate other key pairs in **Domains > Details of [example.org] - 🔎 > Configuration**.

### Links

- [RFC 6376](https://tools.ietf.org/html/rfc6376)
- [RFC 7372 - section 3.1](https://tools.ietf.org/html/rfc7372)

## Domain-based Message Authentication, Reporting and Conformance

[DMARC](https://en.wikipedia.org/wiki/DMARC) is a protocol that standardizes authentication. It tells recipients what
to do when an authentication method fails. DMARC checks the following:

- the domain matches the DKIM key pair (_d=_ field);
- the sending server is listed in the SPF record of the domain (_MAIL FROM_);
- the domain is in the _FROM_ field of the email.

![](images/globalcyberalliance-dmarc.png)

> [!NOTE]
> To use DMARC, you must first set up DKIM and SPF.

### Parameters

|Variable||
|---|---|
|v|Protocol version: `v=DMARC1` (required)|
|pct|Percentage of messages to filter (default: 100)|
|adkim|Alignment with DKIM|
||`s` = strict mode: the domain of the DKIM signature must exactly match the _FROM_|
||`r` = relaxed mode (default)|
|aspf|Alignment with SPF (`s` or `r`)|
|p|Policy in case of failure for the main domain (required)|
||`none` = delivers the email normally|
||`quarantine` = treats the email as suspicious (spam score, flag, or other)|
||`reject` = rejects the email|
|sp|Policy in case of failure for subdomains (`none`, `quarantine`, or `reject`)|
|ruf|Recipient of detailed failure reports|
|fo|Conditions to send a detailed report|
||`1` = DKIM or SPF fails|
||`d` = DKIM fails|
||`s` = SPF fails|
||`0` = both DKIM and SPF fail (default)|
|rua|Recipients of aggregate failure reports|

To set up DMARC, create a `TXT` DNS record. At alwaysdata, you can find it in the **DNS records** tab of the domain:

![](images/dmarc-record.png)

### Links

- [Official website](https://dmarc.org/)
- [RFC 7489](https://tools.ietf.org/html/rfc7489)

-----

Diagrams from [Global Cyber Alliance](https://dmarc.globalcyberalliance.org/)
