---
title: Security bulletin — December 15, 2026 intrusion
description: Timeline, affected data, and recommended actions
date: 2026-12-18
authors: ["Nicolas Ferrari"]
---

> [!IMPORTANT] Updates
> **Update of December 22, 2026 (4:11 p.m. UTC+1):** we added the number and the filing time of the notification to the
> CNIL and CERT-FR, which we filed on December 18, 2026, at 8:00 a.m. (number FR2612180900008).
>
> **Update of December 22, 2026: change the passwords of your mailboxes.** We have identified successful
> unauthorized logins, which occurred during the intrusion, to mailboxes that had an open session on our webmail
> (Roundcube). This information supplements our update of December 19: even though we store mailbox passwords as hashes,
> you must consider them compromised. We have closed all of the open webmail sessions.
>
> **Update of December 19, 2026 (11:05 a.m. UTC+1):** more details about the secrets to renew first. We store the passwords
> that alwaysdata manages as hashes in our database, so they weren't accessible in plain text. These passwords include the
> passwords of your account, mailboxes, and SSH, FTP, or WebDAV access. The most exposed secrets are the
> ones written in plain text in the files of your applications (configuration files, environment variables, third-party
> service keys, and database credentials), your SSH keys, and similar secrets. Renew these secrets first.
>
> **Update of December 18, 2026:** in this bulletin, the phrase “in a targeted way” refers to the type of data that
> the attacker was looking for, that is, secrets (for example, passwords, API keys, and tokens). It doesn't mean that
> some customers or some profiles were targeted more than others.

## Summary

On the morning of December 15, 2026, an attacker got into the alwaysdata infrastructure. Between the attacker's first
action at 6:55 a.m. and their neutralization on December 16 at about 1:30 p.m., they could access all of the data on
our infrastructure, including our customers' data.

The attacker searched customer data for secrets and extracted them in a targeted way. However, we observed no retrieval
of customer files or databases. We did, however, observe successful unauthorized logins to mailboxes that had an open
session on our webmail (Roundcube).

**You must therefore renew all of your secrets immediately—for example, credentials, passwords, tokens, and API keys.**

Our monitoring detected the intrusion on December 15 at 9:55 a.m. Our teams then did everything possible to contain the
attack. They suspended some services as a precaution and fixed the vulnerability that made the intrusion possible. All
services have been restored since December 17.

This bulletin describes the timeline, the affected data, and the actions that we recommend. It complements the
[incident status page](https://status.alwaysdata.com/operation/496/detail/), which we kept up to date during the
emergency.

## Timeline of events

The attacker was active for about 30 hours and 35 minutes, from their first trace (December 15, 6:55 a.m.) to their
neutralization (December 16, about 1:30 p.m.). All times are Paris time (UTC+1).

| Date and time | Event |
| --- | --- |
| Dec 15 · 6:55 a.m. | First trace of attacker activity, identified afterward during the investigation. |
| Dec 15 · 9:55 a.m. | Our monitoring detects the intrusion. The investigation starts. |
| Dec 15–16 | Actions taken to neutralize the attacker: identify and analyze the attacker's traces, fix the initial vulnerability that made the intrusion possible, shut down some services and servers to restrict the attacker, and change all of our secrets. |
| Dec 16 · 11:18 a.m. | We open the incident on the status page and publish the first public notice: intrusion detected, investigation in progress, service interruptions possible. |
| Dec 16 · about 1:30 p.m. | Probable neutralization of the attacker. We have observed no malicious activity since then. |
| Dec 17 · 12:55 p.m. | We automatically renew all customer API tokens and inform each affected customer by email. |
| Dec 17 · 2:36 p.m. | We declare the attack neutralized. All suspended services are restored, and we close the incident on the status page. |
| Dec 18 · 8:00 a.m. | We notify the CNIL and CERT-FR of the personal data breach (number FR2612180900008). |
| Dec 18 | We publish this bulletin. |

## Affected data and services

During the intrusion, the attacker had access to all of the data hosted on the infrastructure. The attacker
automatically scanned the files on the servers to find secrets, such as passwords, API keys, and access tokens, and
then extracted those secrets in a targeted way. We observed no retrieval of customer files or databases. However, the
attacker successfully logged in to mailboxes that had an open session on our webmail (Roundcube). We have closed all of
the webmail sessions.

**Personal data:** the profile information of your account (name, email address, postal address, and phone number) was
accessible.

**Banking data:** we store only IBANs, so IBANs were accessible. We don't store credit card numbers: card payments go
through a PCI DSS-certified payment service provider.

### Hosted data

| Category | Accessible | Retrieval observed |
| --- | --- | --- |
| Website and application files | Yes | No |
| Customer databases | Yes | No |
| Hosted emails | Yes | Successful unauthorized logins to mailboxes that had an open webmail session |
| Account data (identity, contact details, and billing) | Yes | No |
| Credentials and secrets (passwords, SSH keys, and API tokens) | Yes | Yes—targeted extraction |

## Recommended actions

The attacker targeted secrets. Consider all of the secrets on our servers as compromised, whether they give access to
alwaysdata or to third-party services. You must renew all of them: passwords, keys, and tokens, including those of
external services that your applications use.

* Change the password of your alwaysdata account, and turn on two-factor authentication.
* Renew the passwords of your databases, SSH and FTP accounts, and mailboxes.
* Replace your SSH keys.
* Change the secrets in your applications: configuration files, environment variables, and keys for third-party
  services.
* Check the integrity of your files and databases for the period from December 15, 6:55 a.m., to December 16, 1:30 p.m.
* If you process personal data of your own users, assess your obligations toward them.

You don't need to renew your API tokens. We renewed them automatically for all customers on December 17 at 12:55 p.m.,
and we informed you by email. Remember to update the applications that use them.

## Notifications and regulatory obligations

This incident is a personal data breach under the General Data Protection Regulation (GDPR). We are taking the
following actions in parallel:

* **CNIL (French data protection authority) and CERT-FR:** breach notified on December 18, 2026, at 8:00 a.m.
  (notification number FR2612180900008).
* **Customers:** informed by this bulletin and by a personal email today.
* **Criminal complaint:** filing in progress.

We want all of our users to know that our team takes this incident extremely seriously. It is a major incident, and the
first of its kind in our history: alwaysdata turns 20 this year. We will do everything possible to further strengthen
the security of your data. The trust that defines our relationship with you matters deeply to us.

We sincerely apologize for this incident and for the inconvenience that it caused.
