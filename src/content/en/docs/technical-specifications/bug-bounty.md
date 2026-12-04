---
title: Bug bounty
eleventyNavigation:
  key: Bug bounty
  parent: Technical specifications
  order: 99
---

> **[Bug tracker](https://security.alwaysdata.com/)**

## Rules

We believe that no technology is perfect, and that working with skilled security researchers is crucial to identify
weaknesses in our technology. If you think that you found a security bug in our service, then we're happy to work with
you to fix the issue quickly and to make sure that you get a fair reward for your discovery.

Tell us as soon as possible after you discover a potential security issue, and we'll do our best to fix it quickly.
Give us a reasonable amount of time to fix the issue before you disclose it to the public or to a third party.

Test vulnerabilities only on accounts that you own, or on accounts whose owner authorized you to run tests.

Never use a discovery to compromise or exfiltrate data, or to pivot to other systems. Use a proof of concept only to
demonstrate an issue.

If a vulnerability gives access to sensitive information—such as personal information or credentials—then don't save,
store, transfer, or otherwise access this information after the initial discovery. Return all sensitive information
to *alwaysdata*, and don't keep any copy of it.

**Any type of denial-of-service (DDoS) attack is strictly forbidden, as is any interference with the network equipment
and infrastructure of *alwaysdata*.**

Don't exploit the bug further, and don't access internal data to look for other vulnerabilities. We determine the
severity and the reward accordingly.

If you find the same vulnerability several times, then create a single report, and add comments if needed. We reward
you based on your discoveries.

**If you violate any of these rules, then you can become ineligible for a bounty or be removed from the program.**

### Legal considerations

We won't take civil action or file a complaint with law enforcement for accidental, good-faith violations of this
policy. We consider activities conducted in accordance with this policy as "authorized" conduct. We won't file a
complaint against you for circumventing the technological measures that we use to protect the applications in the
scope of this program.

If a third party takes legal action against you and you complied with this security policy, then we'll take steps to
make it known that your actions complied with this policy.

Also, we won't take legal action against you only because you gave us a proof of concept of the security
vulnerability. To make sure that your proof of concept is detailed enough to demonstrate the issue and still follows
the guidelines above, follow the guidelines in the [Proofs of concept](#proofs-of-concept) section below.

## Scope and testing

The research scope includes only the following addresses:

```txt
- https://www.alwaysdata.com
- https://admin.alwaysdata.com
- https://webmail.alwaysdata.com
- https://api.alwaysdata.com
- ssh://ssh-[account].alwaysdata.net
- https://webdav-[account].alwaysdata.net
- ftp://ftp-[account].alwaysdata.net
```

We don't consider vulnerabilities reported on other services or applications.

After we process them, reports are *public*. You can send any private information in a support ticket in [our
administration interface](https://admin.alwaysdata.com/).

When you test a bug, keep the following in mind:

* Use test accounts, so that you don't unintentionally compromise the privacy of our users.
* To demonstrate root permissions with the following primitives in a vulnerable process, use the following commands:
  * Read: `cat /proc/1/maps`
  * Write: `touch /root/[account]`
  * Execute: `id, hostname, pwd`

**Minimize chaos.** Follow the program rules at all times. Don't use automated scanners or tools. These tools include
payloads that can trigger state changes or damage production systems or data.

**Before you cause damage or potential damage: stop, report what you found, and ask for permission to test further.**

Our security analysts review vulnerability reports. Submit reports with our **[bug
tracker](https://security.alwaysdata.com/)**.

*We reject any report sent by email or through our support interface.*

Our analysis is always based on the worst-case exploitation of the vulnerability, and so is the reward that we pay.

We continuously improve our bug bounty program. We aim to respond to incoming submissions as quickly as possible, and
we do our best to fix bugs within 10 days after triage. We pay rewards when the fix is applied.

## Rewards

We offer cash rewards.

The following table only gives an indication of rewards, and doesn't reflect the final decision. *We value quality
reports and proofs of concept.*

|Rating|Vulnerability examples (non-exhaustive list)|CVSS score|Bounty|
|---|---|---|---|
|None||N/A|No bounty|
|Low|Access restricted parts of third-party components or their plugins (blog, forum, and others)|0.1-3.9|Up to €50|
|Medium|Access permissions or configurations of user accounts without access to their content|4.0-6.9|Up to €200|
|High|Access customer data or information|7.0-8.9|Up to €350|
|Critical|Get read or read-write access to the core platform architecture|9.0-10.0|Up to €500|

### Eligibility

We're happy to thank everyone who submits valid reports that help us improve the security of *alwaysdata*. However,
only people who meet the following eligibility requirements can receive a monetary reward:

* You must be the first person to report the vulnerability.
* The vulnerability must be qualified.
* You must report any vulnerability that you find within 24 hours after you discover it, and only through our support
  interface.
* You must send a clear text description of the report, and the steps to reproduce the issue with standard Linux
  tools. We can ask you to send a proof of concept that reproduces the vulnerability—for example, a shell script.
* You must avoid tests that can degrade or interrupt our service. Don't use automated tools, and limit the number of
  requests per second.
* You must not disclose, modify, or destroy user data.
* You must not be a current employee of *alwaysdata* or of one of its subcontractors, or a former employee who left
  less than 1 year ago.

You must not disclose any vulnerability, even partially, before the fix is applied and we agree to the publication.

## Proofs of concept

* XSS: for XSS, a simple `alert(document.domain)` is enough.
* RCE: run only harmless code. See the [Scope and testing](#scope-and-testing) section.
* SQLi: report it as soon as you get an SQL error that indicates an SQL injection, or as soon as you can disclose the
  version number of the SQL server.
* Invalid redirect: set the redirect endpoint to `http://example.org` *if possible*.
* CSRF: attach a file that demonstrates the issue, or paste the code in a code block in your report.
* SSRF: don't explore internal networks. Report as soon as you think that you have a potential SSRF issue, and we'll
  investigate it for you.
* LFI: the same applies here. Don't go against the guidelines in the [Rules](#rules) section. We investigate LFI reports
  in a development environment to make sure that they're valid.

## Qualified vulnerabilities

* SQL injection
* An unwanted numeric user ID (even your own) in views, which lets you forge requests
* Exposure of sensitive member information[^1]
* Exposure of internal tools
* Exposure of configuration files or secrets
* Directory traversal issues
* Local file access and manipulation (LFI, RFI, XXE, SSRF, XSPA)
* Local file disclosure (LFD)
* Code injections (HTML, JS, SQL, PHP, and others)
* Cross-site scripting (XSS)
* Cross-site request forgery (CSRF) with a real security impact
* Server-side request forgery (SSRF)
* Open redirect
* Remote code execution (RCE)
* Broken authentication and session management
* Insecure direct object references
* CORS with a real security impact
* Missing "secure" flags on authentication cookies
* Access control issues
* Horizontal and vertical privilege escalation

## Invalid reports

We don't accept the following vulnerability reports:

* Any hypothetical vulnerability or best practice without an exploitable POC
* Login, logout, unauthenticated, or low-value CSRF
* Missing security-related HTTP headers that don't directly lead to a vulnerability
* Presence or absence of SPF or DMARC records
* Reports about insecure SSL/TLS ciphers, unless you have a working POC
* Brute-force or password reuse attacks
* User enumeration attacks
* Premium phone number attacks
* Disclosure of known public files or directories—for example, robots.txt
* Mass automated actions on the platform with bots or crawling, unless they collect sensitive member information
* Self-XSS
* Missing cookie flags
* SSL/TLS best practices
* Mixed content warnings
* Denial-of-service attacks
* XSS on the "HTTP Host Header"
* Clickjacking or UI redressing
* Software version disclosure
* Stack traces or path disclosure
* Physical or social engineering attempts
* Recently disclosed vulnerabilities (same day)
* Presence of the autocomplete attribute on web forms
* Vulnerabilities that affect outdated browsers or platforms
* Issues that require physical access to the victim's computer, device, or interface—for example, if the victim left
  it open, or if the attacker is the victim
* Logout and other low-severity CSRF instances
* Reports from automated web vulnerability scanners (Acunetix, Vega, and others) that weren't validated
* Reports about third-party applications that we provide to our customers but that aren't directly part of our system
  (phpMyAdmin, Roundcube Webmail, and others), if the vulnerability doesn't directly expose customer data or metadata
* Reports about third-party applications that we provide to our customers but that aren't directly part of our system
  (phpMyAdmin, Roundcube Webmail, and others), unless the vulnerability that exposes user data or metadata was fixed in
  the released version more than one month ago and we aren't up to date
* Reports about known vulnerabilities in subcomponents—for example, OpenSSH—that were just disclosed. We aim to apply
  security patches within 30 days, so reports about recently disclosed vulnerabilities aren't relevant.
* Reports about sites or applications that our customers host, unless the vulnerability comes from our platform in
  combination with the customer's application
* Reports about vulnerabilities in third-party applications that we use, which are unknown, unfixed, or fixed in
  unreleased versions

Note the following:

* Account names are [accessible in many different
  ways](/en/docs/web-hosting/remote-access/misc#list-accounts).
* `.alwaysdata.net` addresses belong to our customers' accounts. Their vulnerabilities aren't our responsibility.
  * This includes cases where customers disclose their login details.
* The `/tmp` directory is a [shared directory](/en/docs/web-hosting/remote-access/misc#tmp-directory).
* `https://files.alwaysdata.com` and `https://share.alwaysdata.com` serve public files.
* The password reset link expires after 3 days or at the next login to the administration interface.
* Users can reuse an old password. This isn't a [best practice listed by
  NIST](https://pages.nist.gov/800-63-3/sp800-63-3.html).
* Email verification, whether at sign-up, when you change profile information, or in other cases, is only a practice,
  not a vulnerability.
* HTML injections and XSS in the administration interface only target the attacker, so they can't be vulnerabilities.
* We don't use a CDN, and our IP addresses are public.
* The version number of the software that we use [isn't a reliable
  indicator](/en/docs/technical-specifications/security-upgrades).

[^1]: Name, phone number, email, physical address, and physical ID card.
